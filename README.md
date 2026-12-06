# Sales Invoice Generator

A desktop sales invoicing application built with Java Swing. It lets users create and manage invoices and their line items, view calculated totals, and load or save invoice data using separate CSV files.

## Features

- View invoice records and their items in tables.
- Create and delete invoices.
- Add and delete items associated with an invoice.
- Calculate line totals from item price and quantity, and calculate invoice totals from its lines.
- Import invoice headers and invoice lines from separate CSV files.
- Export invoice headers and lines to separate files.

## Technology

- Java Swing
- Java 19
- Apache Ant build (NetBeans project)

The project has no external library dependencies declared in its build configuration.

## Project structure

```text
.
├── build.xml
├── manifest.mf
├── nbproject/                         # NetBeans project and Ant configuration
└── src/salesinvoicegenerator/
    ├── controller/ControllerControl.java
    ├── model/                         # Invoice and line models and table models
    └── view/                          # Main window and invoice/item dialogs
```

The main class is `salesinvoicegenerator.view.InvoiceFrame`.

## Prerequisites

- JDK 19
- Apache Ant, or Apache NetBeans with Ant support

The NetBeans project configuration sets both Java source and target versions to 19.

## Build and run

Clone the repository:

```bash
git clone https://github.com/AbdelrahmanAkl/JavaProject.git
cd JavaProject
```

Build the application JAR with Ant:

```bash
ant clean jar
```

Run the application from the project:

```bash
ant run
```

You can also open the project in NetBeans and use **Run Project**.

## CSV import and export format

The application works with two comma-separated files:

**Invoice header file** — one invoice per row:

```text
invoiceNumber,date,customerName
```

**Invoice line file** — one item per row, associated by invoice number:

```text
invoiceNumber,itemName,itemPrice,quantity
```

When importing, select the invoice header file first, then the line-item file. When exporting, choose a destination for the header file and then a separate destination for the line-item file.

The current implementation reads and writes simple comma-delimited rows. Avoid commas inside customer or item names, and keep dates in the format accepted by the application.

## Notes

- Imported invoice lines must reference an invoice number present in the header file.
- Date validation is performed when a new invoice is created. Check the input format shown by the application if a date is rejected.
- No database is configured; invoice data is kept in memory until saved to files.
