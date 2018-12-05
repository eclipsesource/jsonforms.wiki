# Feature overview
This should give an overview over the features each renderer sets provides.
<br>
<br>

| JSONSchema Feature | Render Style          | React Material | Angular Material |  Ionic |  React Vanilla |
| :----------------: | :-------------------: | :------------: | :--------------: | :----: | :------------: |
| boolean            | checkbox<br>toggle    | x<br>-         | x<br>x           | x<br>x | x<br>-         |
| integer            | number<br>text        | x<br>-         | -<br>x           | -<br>x | x<br>-         |
| number             | number<br>text        | x<br>-         | -<br>x           | -<br>x | x<br>-         |
| number -> range    | slider                | x              | x                | x      | x              |
| string             | text<br>textarea      | x<br>x         | x<br>x           | x<br>x | x<br>x         |
| enum               | combo<br>autocomplete | x<br>-         | -<br>x           | x<br>- | x<br>-         |
| string -> date     | date field            | x              | x                | x      | x              |
| string -> time     | time field            | x              | -                | -      | x              |
| string -> datetime | datetime field        | x              | -                | -      | x              |
| object             | vertical grid         | x              | x                | x      | -              |
| array -> simple    | simple type list      | x              | -                | -      | x              |
| array -> object    | table                 | x              | -                | -      | x              |
| array -> object    | list with detail      | x              | x                | x      | -              |
| oneOf              | tabs                  | x              | -                | -      | -              |
| allOf              | vertical grid         | x              | -                | -      | -              |
| anyOf              | tabs                  | x              | -                | -      | -              |
|||<br><br>||||
| **UISchema Feature** | **Render Style**  | **React Material** | **Angular Material** | **Ionic** | **React Vanilla** |
| vertical layout      | vertical grid     | x                  | x                    | x         | x         |
| horizontal layout    | horizontal grid   | x                  | x                    | x         | x |
| categorization       | tabs              | x                  | x                    | x         | x        |
| group                | group             | x                  | x                    | x         | x |
| label                | header text       | x                  | x                    | x      | x |