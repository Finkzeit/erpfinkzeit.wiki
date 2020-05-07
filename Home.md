Welcome to the erpfinkzeit wiki!

# CLI functions
## Sync all materials
This will sync all items that are marked as "Sync as materials to ZSW"

    $ bench execute finkzeit.finkzeit.zsw.sync_materials

## Sync all activities
This will sync all items that are marked as "Sync as activity to ZSW"

    $ bench execute finkzeit.finkzeit.zsw.sync_activities

# JS integration functions
This section contains ERPNext custom script snippets to include ZSW directly in doctypes.

## Update customer to ZSW (on Customer)
    function update_zsw(frm) {
        var active = 0;
        if (!frm.doc.disabled) {
            active = 1;
        }
        frappe.call({
            "method": "finkzeit.finkzeit.zsw.update_customer",
            "args": { 
                'customer': frm.doc.name,
                'customer_name': frm.doc.customer_name,
                'active': active,
                'kst': 'Main',
                'tenant': "ZSW"
            },
            "callback": function(response) {
                frappe.show_alert( __("ZSW aktualisiert") );
            }
        });
    }

## Update material to ZSW (on Item)
    function update_zsw(frm) {
        var active = 0;
        if (!frm.doc.disabled) {
            active = 1;
        }
        frappe.call({
            "method": "finkzeit.finkzeit.zsw.update_material",
            "args": { 
                'item_code': frm.doc.item_code,
                'item_name': frm.doc.item_name,
                'active': active
            },
            "callback": function(response) {
                frappe.show_alert( __("ZSW aktualisiert") );
            }
        });
    }
