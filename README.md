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
