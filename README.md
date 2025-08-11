# Fake Data Generator

A Python tool for generating realistic fake CSV datasets for testing, prototyping, and demos. Supports predefined schemas, manual field configuration, and custom config files (JSON/YAML).

## Features

- Generate CSV files for common scenarios: Employees, Departments, Sales, Customers, Orders, Products, Students, Courses, Enrollments.
- Manual mode: define your own fields and data types interactively.
- Custom config mode: use a JSON or YAML schema to specify files, fields, and relationships.
- Supports linking fields between files (foreign keys).
- Uses [Faker](https://faker.readthedocs.io/) for realistic data.

## Usage

1. **Install dependencies:**
   ```sh
   pip install faker tabulate pyyaml
   ```

2. **Run the generator:**
   ```sh
   src/main.py
   ```

3. **Choose a mode:**
   - Predefined schemas (Employees, Customers, Students)
   - Manual field configuration
   - Custom config file ([Sample/schema.json](Sample/schema.json) or [Sample/schema.yaml](Sample/schema.yaml))

4. **Generated CSV files** are saved in the `output/` directory.

## Custom Config Example

See [Sample/schema.json](Sample/schema.json) or [Sample/schema.yaml](Sample/schema.yaml) for examples.

## Project Structure

```
Fake Data Generator
├── src
│   ├── main.py
│   └── utils.py
├── Sample
│   ├── schema.json
│   └── schema.yaml
├── output
│   ├── # Generated CSV files
└── README.md    
```

## Data Types Supported

- `name`, `email`, `phone`, `address`, `city`, `country`, `date`, `company`, `job`, `age`
- `integer:min:max` (e.g., `integer:1:100`)
- `float:min:max` (e.g., `float:10.5:99.9`)
- `word`, `sentence`
- `link:<ParentFieldName>` (foreign key from previous file)
- `Custom:opt1,opt2,opt3` (choose from custom options)

---

**Author:** Kaushik Chakraborty (365506)

## License

This project is open source and available under the MIT License.