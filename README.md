# 📂 Auto File Organizer

<p align="center">
  <strong>Organize Files Automatically with Python</strong>
</p>

<p align="center">
  A simple Python automation tool that automatically sorts files into categorized folders based on their file extensions.
</p>

---

## 🌟 Overview

**Auto File Organizer** is a Python-based file management automation project designed to organize files into separate folders according to their file types.

Instead of manually sorting files, this script scans a source directory, identifies file extensions, and moves files into their corresponding category folders.

The project uses Python's built-in `os` and `shutil` modules to automate file organization.

## ✨ Features

- Automatically scans files in a source directory.
- Identifies file types using extensions.
- Creates category folders automatically.
- Moves files into their appropriate folders.
- Supports multiple file formats.
- Places unrecognized file types into an `Others` folder.
- Displays file movement information in the terminal.
- Provides a completion message after organizing files.

## 🗂️ Supported File Categories

| Category | Supported Extensions |
|---|---|
| Images | `.jpg`, `.jpeg`, `.png`, `.gif` |
| Videos | `.mp4`, `.mkv`, `.avi`, `.mov` |
| Documents | `.pdf`, `.docx`, `.txt`, `.xlsx`, `.pptx` |
| Music | `.mp3`, `.wav` |
| Code | `.py`, `.java`, `.cpp`, `.html`, `.css`, `.js` |
| Archives | `.zip`, `.rar`, `.7z` |
| Others | All remaining file extensions |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| `os` | Directory creation and file handling |
| `shutil` | Moving files between directories |

## 📁 Project Structure

```text
AutoFileOrganizer_By_Chahat/
│
├── sample_files/
│   ├── photo.jpg
│   ├── video.mp4
│   ├── document.pdf
│   ├── music.mp3
│   └── script.py
│
├── organized_files/
│   ├── Images/
│   ├── Videos/
│   ├── Documents/
│   ├── Music/
│   ├── Code/
│   ├── Archives/
│   └── Others/
│
├── main.py
└── README.md
```

*The structure is illustrative; adjust filenames to match your actual repository.*

## ⚡ Getting Started

### Prerequisites

- Python 3.x
- Basic knowledge of Python
- No external packages required

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd AutoFileOrganizer_By_Chahat
```

### 3. Add Sample Files

Place the files you want to organize inside:

```text
sample_files/
```

### 4. Run the Script

```bash
python main.py
```

The script will create the required folders inside `organized_files/` and move the supported files into their respective categories.

## 💻 How It Works

1. **Source Selection:** Defines the directory containing the files.
2. **Destination Creation:** Creates the main output directory.
3. **Category Creation:** Creates folders for each supported file category.
4. **Extension Detection:** Reads each file's extension.
5. **File Classification:** Matches the extension against the category dictionary.
6. **File Movement:** Moves the file using `shutil.move()`.
7. **Completion:** Displays a message when the organization process finishes.

## 📸 Example Output

```text
photo.jpg → Images
video.mp4 → Videos
document.pdf → Documents
music.mp3 → Music
script.py → Code
archive.zip → Archives

Done Organizing!
```

## 🎯 Learning Outcomes

Through this project, I practiced:

- Python file handling.
- Working with directories and paths.
- Using dictionaries and loops.
- File extension detection.
- Automating repetitive tasks.
- Using built-in Python libraries.
- Organizing files programmatically.

## 🔮 Future Improvements

- Add a graphical user interface.
- Support drag-and-drop file organization.
- Detect duplicate filenames.
- Add duplicate-file handling to prevent overwriting.
- Support additional file formats.
- Allow users to select custom source and destination folders.
- Add an undo option for file movements.

## 👨‍💻 Developer

**Chahat Kumar**

- GitHub: [@chahat777](https://github.com/chahat777)
- LinkedIn: [Chahat Kumar](https://www.linkedin.com/in/chahat-kumar-0134b2255/)

## 🤝 Contributions

Suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a Pull Request.

---

<p align="center">
  <strong>Less Manual Work. More Automation. 🚀</strong>
</p>
