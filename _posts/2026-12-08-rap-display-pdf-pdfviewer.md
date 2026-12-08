---
title: "ABAP RAP - Display PDF Using PDFViewer in Fiori Elements"
date: 2026-12-08 08:00:00 +0530
categories: [ABAP RAP]
tags: [rap, abap, fiori-elements, ui5, pdfviewer]
description: "Learn how to retrieve PDF content using a RAP function and display it directly in a Fiori Elements application using SAPUI5 PDFViewer."
---

Hello Everyone! 👋

Recently, I shared how to integrate a UI5 application built using ABAP2UI5 into a RAP Fiori Elements application.

If you haven't seen that post yet, you can check it out here:

[Integrating ABAP2UI5 into a Fiori Elements Application](https://www.linkedin.com/feed/update/urn:li:activity:7534615551407575041/)

Following that post, a few people asked how to achieve similar functionality using the standard UI5 approach, particularly with custom JavaScript and the SAPUI5 PDFViewer.

So, I thought I'd share my approach to displaying PDF content directly in a Fiori Elements RAP application using the PDFViewer.

The idea is to retrieve the PDF content from the RAP backend and handle the rendering on the UI5 side using the standard PDFViewer control.

Below is the step-by-step implementation.

---

### 1. Create an Abstract Entity

First, create an abstract entity to hold the PDF details, including the filename, MIME type, and file content.

```abap
@EndUserText.label: 'Get PDF'
define abstract entity ZD_PDFContent
{
  filename    : abap.char(255);
  mimetype    : abap.char(128);
  filecontent : abap.string(0);
}
```

---

### 2. Add a Function to the BDEF

Here, we can use either an action or a function.

Since my requirement is only to retrieve the PDF content without changing or updating anything in the business object, I'm using a function.

For more information about RAP functions and how they differ from actions, refer to the official SAP documentation:

[Functions in ABAP RAP](https://help.sap.com/docs/abap-cloud/abap-rap/functions)

Add the following function to your behavior definition:

**Interface Behavior Definition:**

```abap
....
define behavior for ZR_RootEntity alias RootEntity
...
{
  ....
  function getPdf result [0..1] ZD_PDFContent;
}
```

Expose the function in the projection behavior definition:

**Projection Behavior Definition:**

```abap
projection;
...
define behavior for ZR_RootEntity alias RootEntity
{
  ....
  use function getPdf;
}
```

---

### 3. Implement the Function

Now, implement the function and populate the PDF details.

```abap
METHOD getPdf.
  LOOP AT keys ASSIGNING FIELD-SYMBOL(<fs_key>).

    " PDF generation logic goes here

    APPEND VALUE #(
      %tky = <fs_key>-%tky
      %param = VALUE #(
        filename    = 'filename.pdf'
        mimetype    = 'application/pdf'
        filecontent = PDFContent " Base64 content
      )
    ) TO result.

  ENDLOOP.
ENDMETHOD.
```

Here, we return the PDF content along with the filename and MIME type through the function result.

---

### 4. Add a Custom Action to the List Report or Object Page

Using Fiori tools, add a custom action to the List Report or Object Page.

For reference:
- [Maintaining Extension-Based Elements - SAP Help](https://help.sap.com/docs/bas/developing-sap-fiori-app-in-sap-business-application-studio/maintaining-extension-based-elements#loio76374b198e514b39a96176094bb8aa1b)
- [Adding Custom Actions Using Extension Points - SAPUI5 Documentation](https://github.com/SAP-docs/sapui5/blob/main/docs/06_SAP_Fiori_Elements/adding-custom-actions-using-extension-points-7619517.md)

Example configuration in the manifest.json:

```json
...
"settings": {
  "contextPath": "/ContextPath",
  "controlConfiguration": {
    "actions": {
      "ViewDocument": {
        "press": "applicationid.ext.controller.ActionHandler.ShowPDF",
        "visible": true,
        "enabled": true,
        "requiresSelection": true,
        "text": "View Document"
      }
    }
  }
}
...
```

---

### 5. Implement the Custom Action Handler

Now, add the following logic to your custom action handler (ActionHandler.js).

The implementation does the following:
- Calls the RAP bound function.
- Retrieves the PDF content in Base64 format.
- Converts the Base64 content into a Blob URL.
- Opens the PDF using the SAPUI5 PDFViewer.

```javascript
sap.ui.define([
    "sap/m/MessageToast",
    "sap/m/MessageBox",
    "sap/m/PDFViewer",
    "sap/base/security/URLListValidator",
    "sap/ui/core/BusyIndicator"
], function (MessageToast, MessageBox, PDFViewer, URLListValidator, BusyIndicator) {
    "use strict";

    // Allow blob: URLs in PDFViewer
    URLListValidator.add("blob");

    // Bound function name from $metadata
    const FUNCTION_NAME = "com.sap.gateway.srvd.<your_service_binding_name>.v0001.getPdf(...)";

    let oPdfViewer;

    function base64ToBlobUrl(sBase64, sMime) {
        const sBin = atob(sBase64);
        const aBytes = Uint8Array.from(sBin, (c) => c.charCodeAt(0));

        return URL.createObjectURL(
            new Blob([aBytes], {
                type: sMime || "application/pdf"
            })
        );
    }

    function showPdf(sUrl, sTitle) {
        oPdfViewer = oPdfViewer || new PDFViewer({
            isTrustedSource: true
        });

        oPdfViewer.setSource(sUrl);
        oPdfViewer.setTitle(sTitle);
        oPdfViewer.open();
    }

    return {
        ShowPDF: async function (oContext, aSelectedContexts) {

            const oBindingContext = oContext ||
                (aSelectedContexts && aSelectedContexts[0]);

            if (!oBindingContext) {
                MessageToast.show("Please select an employee.");
                return;
            }

            const oFunction = oBindingContext.getModel().bindContext(
                FUNCTION_NAME,
                oBindingContext
            );

            BusyIndicator.show(0);

            try {
                await oFunction.execute();

                const oResult = oFunction.getBoundContext().getObject();

                if (!oResult || !oResult.filecontent) {
                    MessageBox.warning("No PDF content was returned.");
                    return;
                }

                showPdf(
                    base64ToBlobUrl(oResult.filecontent, oResult.mimetype),
                    oResult.filename
                );

            } catch (oError) {
                MessageBox.error(
                    oError.message || "Failed to generate the PDF."
                );
            } finally {
                BusyIndicator.hide();
            }
        }
    };
});
```

---

![PDF Viewer Popup](/assets/images/PopupPdfViewer.png)


📖 **References:**
- [Functions in ABAP RAP](https://help.sap.com/docs/abap-cloud/abap-rap/functions)
- [Maintaining Extension-Based Elements - SAP Help](https://help.sap.com/docs/bas/developing-sap-fiori-app-in-sap-business-application-studio/maintaining-extension-based-elements#loio76374b198e514b39a96176094bb8aa1b)
- [Adding Custom Actions Using Extension Points - SAPUI5 Documentation](https://github.com/SAP-docs/sapui5/blob/main/docs/06_SAP_Fiori_Elements/adding-custom-actions-using-extension-points-7619517.md)
