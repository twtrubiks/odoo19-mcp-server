---
name: sale-quote-to-invoice
description: Create an Odoo sales quotation, confirm it into a sales order, and invoice it. Use when the user asks to quote, sell, or bill a customer for products through the Sales app (sale.order).
---

# Sales: quotation to invoice

This workflow needs the Odoo Sales app. If `list_models(name_filter="sale.order")`
does not return `sale.order`, tell the user the Sales app is not installed and stop.

Stop wherever the user's request ends. A request for a quotation ends after step 3.
Never confirm, invoice, or post unless the user asked for that step.

## Calling Odoo methods

Every `execute_method` call in this workflow passes record IDs by name:

```
execute_method(model="sale.order", method="action_confirm", kwargs={"ids": [42]})
```

Do not put IDs in `args`. Positional arguments need an Odoo group that most users
lack, and the call fails with a 403.

## Steps

### 1. Resolve the customer and products

Find IDs with `search_records`. Never guess an ID.

- Customer: `res.partner`, fields `["name", "email", "vat"]`.
- Products: `product.product` (not `product.template`), domain
  `[["sale_ok", "=", true], ...]`, fields `["display_name", "default_code", "list_price"]`.

If a name matches more than one record, show the matches and ask which one.
If nothing matches, ask. Do not create a customer or product unless the user asks.

### 2. Create the quotation

```
create_record(model="sale.order", values={
  "partner_id": 7,
  "order_line": [
    [0, 0, {"product_id": 31, "product_uom_qty": 2}],
    [0, 0, {"product_id": 45, "product_uom_qty": 1, "price_unit": 990}]
  ]
})
```

Each line is `[0, 0, {...}]`. Leave out `price_unit` to use the customer's pricelist
price; set it only when the user gave a price.

### 3. Read it back and show the user

`read_records` on the new ID with fields
`["name", "state", "amount_untaxed", "amount_tax", "amount_total", "currency_id"]`.
Report the order number, the totals, and the `_url`. The order is a quotation
(`state` is `draft`) and can still be edited with `update_record`.

### 4. Confirm the order

Confirming turns the quotation into a sales order and can create deliveries or
other documents, depending on the installed apps. Ask the user first, quoting the
order number and total.

```
execute_method(model="sale.order", method="action_confirm", kwargs={"ids": [42]})
```

Read `state` again. It must be `sale`.

### 5. Create the invoice

Read `invoice_status` on the order.

- `to invoice`: continue.
- `no`: nothing can be invoiced yet. The usual reason is that the products are
  invoiced on delivered quantities and nothing has been delivered. Tell the user
  and stop.
- `invoiced`: an invoice already covers the order, possibly still a draft. Read
  `invoice_ids` and report those instead of creating another.

Invoices are created through a wizard. `sale.order` has no public method for this;
calling `_create_invoices` fails with "Private methods cannot be called remotely".

```
create_record(model="sale.advance.payment.inv", values={
  "sale_order_ids": [[6, 0, [42]]],
  "advance_payment_method": "delivered"
})
execute_method(model="sale.advance.payment.inv", method="create_invoices",
               kwargs={"ids": [<wizard id>]})
```

Ignore the return value of `create_invoices`; it is a screen action for the web
client. Read `invoice_ids` on the order, then `read_records` on `account.move` with
fields `["name", "state", "amount_total", "invoice_date", "payment_state"]`.
The invoice is a draft: `state` is `draft`, and `name` and `invoice_date` are empty
until it is posted. Identify it to the user by its `_url` and total.

For a down payment, use `"advance_payment_method": "percentage"` with `"amount"`
(a percentage), or `"fixed"` with `"fixed_amount"`. A down payment takes one order
at a time.

### 6. Post the invoice

Posting assigns the invoice number and writes accounting entries. It cannot be
undone by deleting, and localisation or e-invoicing apps may send the invoice to
a tax authority when it is posted. Post only when the user explicitly asks for it,
and confirm the invoice total first.

```
execute_method(model="account.move", method="action_post", kwargs={"ids": [88]})
```

## When something goes wrong

- A tool error from Odoo is not an empty result. Report the message to the user.
  Do not retry the same call unchanged.
- "Some orders are not in a state requiring confirmation": the order is already
  confirmed or cancelled. Read `state` and report it.
- "Cannot create an invoice. No items are available to invoice": see step 5, `no`.
- To back out: a draft invoice can be removed with `delete_record`. A sales order
  is cancelled with `action_cancel` (this also cancels its draft invoices); a
  locked order must be unlocked by the user in Odoo first. A posted invoice needs
  a credit note, which the user should create in Odoo.
