# RestGest

Windows desktop application for managing a chain of restaurants. Built as the Desenvolvimento de Aplicações (DA) project, with the Scrum management side covered by the Metodologias de Desenvolvimento de Software (MDS) report. The UI is in Portuguese.

## Features

- Register, select and remove restaurants, each with its own address and menu.
- Register and manage clients (name, phone, tax number, address) and workers (position, salary, restaurant).
- Register menu items (photo, ingredients, price, category, availability) and add them to a restaurant menu.
- Manage categories and payment methods, each of which can be active or inactive.
- Create orders with several menu items, assign a client, and take payments by payment method.
- Order states: Recebido, Em Processamento, Cancelado, Concluido.
- Cancel or finish an order, and browse the order history.
- Each order is written to a text receipt (see [Runtime output](#runtime-output)).

## Course

Programação de Sistemas de Informação (TeSP PSI), Politécnico de Leiria, 2021/22, 1st year, 2nd semester. Group PL 2-G.

## Team

- Fernando Videira ([@FernandoJVideira](https://github.com/FernandoJVideira))
- João Ferreira ([@JPTRON](https://github.com/JPTRON))
- Rodrigo Carreira ([@RFCarreira33](https://github.com/RFCarreira33))

## Stack

- C# Windows Forms, .NET Framework 4.7.2
- Entity Framework 6.2, model-first (`Model1.edmx`)
- SQL Server LocalDB
- Guna.UI and Guna.UI2 WinForms, vendored under `app/`

## Requirements

- Windows
- Visual Studio with the .NET desktop development workload
- SQL Server Express LocalDB

## Setup

1. Create a LocalDB database named `Projeto` on `(localdb)\MSSQLLocalDB`. The connection string is in `app/Projeto_Principal/App.config`.
2. Run `app/Projeto_Principal/Model1.edmx.sql` against that database. This must happen before the first run.
3. Open `app/Projeto_Principal.sln` in Visual Studio.
4. Restore the NuGet packages (EntityFramework 6.2.0).
5. Run with F5.

## Runtime output

Orders are exported as `<order id>.txt` receipts to a `pedidos` folder in the working directory of the executable (normally `app/Projeto_Principal/bin/Debug/pedidos/`). The folder is created at runtime and is gitignored build output.

## Data model

Defined in `app/Projeto_Principal/Model1.edmx` and `Model1.edmx.sql`.

- `Pessoa`: name, phone, address. `Cliente` (tax number, total spent) and `Trabalhador` (position, salary) specialise it.
- `Morada`: street, city, country, postal code. Used by `Pessoa` and `Restaurante`.
- `Restaurante`: name, address, workers, menu items.
- `Categoria`: name, active flag.
- `ItemMenu`: name, photo, ingredients, price, category.
- `Pedido`: total value, `Estado`, restaurant, worker, client, items.
- `Estado`: order state.
- `Pagamento`: value, order, `MetodoPagamento`.
- `MetodoPagamento`: name, active flag.

## Structure

```
app/
  Projeto_Principal.sln
  Projeto_Principal/       WinForms project, EF model, App.config, SQL script
  Guna.UI WinForms/        vendored Guna.UI
  Guna.UI2 WinForms/       vendored Guna.UI2
doc/
  IPL-TeSP-PSI-MDS-2122_Projeto_DA.docx
```

## Report

[doc/IPL-TeSP-PSI-MDS-2122_Projeto_DA.docx](doc/IPL-TeSP-PSI-MDS-2122_Projeto_DA.docx) (Portuguese): business logic, competitor analysis, mockups and sprint log.

## Status

Archived. The repository cleanup (root `.gitignore`, this README) did not build or run the project.
