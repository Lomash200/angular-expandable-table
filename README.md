
# angular-expandable-table
# Angular Expandable Table

## 📌 Overview

This project is part of the assignment (Task 3) and demonstrates an expandable table built using Angular. The table displays hierarchical data fetched from a JSON file, allowing rows to expand and show nested child rows.

---

## 🚀 Features

* Expandable rows with nested child data
* Multi-level hierarchy support
* Multi-row selection
* Selected rows remain highlighted until toggled
* Clean and responsive UI

---

## 🛠️ Tech Stack

* Angular
* TypeScript
* HTML
* CSS

---

## 📂 Project Structure

```
src/
 ├── app/
 │    ├── table/
 │    │    ├── table.ts
 │    │    ├── table.html
 │    │    ├── table.css
 │    ├── app.ts
 │    ├── app.html
 │    ├── app.css
 ├── assets/
 │    └── data.json
```

---

## 📊 Sample Data

```
{
  "rows": [
    {
      "id": "1",
      "text1": "text 1.1",
      "text2": "text 1.2",
      "children": []
    },
    {
      "id": "2",
      "text1": "text 2.1",
      "text2": "text 2.2",
      "children": [
        {
          "id": "2.1",
          "text1": "text 2.1.1",
          "text2": "text 2.1.2",
          "children": [
            {
              "id": "2.1.1",
              "text1": "text 2.1.1.1",
              "text2": "text 2.1.1.2",
              "children": []
            }
          ]
        }
      ]
    }
  ]
}
```

---

## ▶️ How to Run

1. Install dependencies:

```
npm install
```

2. Run the project:

```
ng serve
```

3. Open in browser:

```
http://localhost:4200
```

---

## 🎯 Functionality

* Click on a row to expand/collapse child rows
* Supports nested children at multiple levels
* Click on rows to select/deselect
* Selected rows remain highlighted

---

## 💡 Notes

* Data is loaded from a local JSON file
* No backend is required for this task
* UI is kept simple as per requirements

---

## 📌 Author

Lomash Badole
<<<<<<< HEAD
=======
=======
# AngularNestedExpandableTable

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.2.5.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
>>>>>>> 44f6bf1 (initial commit)
>>>>>>> 1cae9d5 (Task3)
