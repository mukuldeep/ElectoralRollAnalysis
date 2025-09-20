# ElectoralRollAnalysis

**ERAnalysis** is a tool that processes Electoral Roll (PDF) files, extracts text using OCR, and exports the structured data in JSON format.

It is designed to make electoral data easier to parse, analyze, and integrate into other systems.



## 📦 Features

- Accepts an Electoral Roll PDF file as input
- Uses OCR to extract and parse the data
- Automatically generates a JSON export at `export/vd_xxx_xxx_x_px.json`
- Works cross-platform (Linux, Windows, macOS) with Java


## 🚀 Getting Started

### 1. Install Requirements

- Java 8+ must be installed.\
  Verify by running:

  ```bash
  java -version
  ```

- If your setup requires it, ensure [Tesseract OCR](https://tesseract-ocr.github.io/tessdoc/Installation.html) is installed and available in your system `PATH`.


### 2. Clone Repository

```bash
git clone https://github.com/mukuldeep/ElectoralRollAnalysis.git
cd ElectoralRollAnalysis
```

### 3. Get the JAR

The pre-built JAR file will be automatically downloaded and placed inside the project folder as part of cloning the repo.


### 4. Run the Program

Run the tool by providing the path to the Electoral Roll PDF:

```bash
java -jar ErAnalysis.jar /path/to/electoral_roll.pdf
```

## 📂 Output

After running, the extracted data will be saved in the following location:

```
export/vd_xxx_xxx_x_px.json
```

### Example JSON Output:

```json
[
    {
        "vid": "voter id",
        "sno": "serial no",
        "body": "Name, Husbands/Father Name, House Number, Age, Gender data in key value pair with new line chars"
    }
]
```


## ⚙️ Requirements

- Java 8 or later
- Tesseract OCR (if your build depends on OCR binaries)


## 🎜 License

This project is open-source under the **MIT License**.\
Feel free to use, share, and modify it.


## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you’d like to change.


## 💜 Acknowledgements

- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)
- Open-source Java libraries used in this project



