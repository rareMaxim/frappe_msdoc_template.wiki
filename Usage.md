## Add templates

* Open Frappe and navigate to `my.site.net/app/document-template`
* Create a new document and fill in the doctype field. Buttons will be added for the selected doctype (later), which will allow you to download ready-made documents.
* Add to child table templates in .docx or/and .xlsx formats.
![image](https://github.com/user-attachments/assets/53be1889-ed3a-4d1b-b1c8-1aaf8fb53ea0)


## Add buttons for generating templates
> I'm currently looking for a way to add buttons to generate templates based on the filled in information to the Document Template doctype without your help, but I can't. If you have any ideas on how to do this, please let me know.

At this stage, to add template generation buttons, you need to do the following:
1. Open the js file of the document for which you want to add template generation buttons
2. Add the following code:
```
function register_template_buttons(frm) {
    frappe.require('/assets/frappe_msdoc_template/js/template.api.js', () => {
        build_template_buttons(frm)
    })
};

frappe.ui.form.on("Your Doctype", {
    refresh(frm) {
        register_template_buttons(frm);
    }
});

```
![image](https://github.com/user-attachments/assets/f51459e7-2456-4bcf-83c9-4498d918d699)

