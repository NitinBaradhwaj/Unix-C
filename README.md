# Unix-C

# Character Writer Program

## 📌 Purpose
This program reads **exactly 10 characters** from the user and writes them into a new file named `output.txt`.  
It uses **UNIX system calls** (`open`, `read`, `write`, `close`) instead of standard C functions like `scanf` or `fprintf`.

---

## ⚙️ System Calls Used
- **open()** → Creates or opens a file (`output.txt`) for writing.
- **read()** → Reads input directly from the keyboard (stdin).
- **write()** → Writes exactly 10 characters into the file.
- **close()** → Closes the file safely after writing.

---

## 🔑 Logic Explained
1. **While Loop (`while(1)`)**  
   Used to **keep asking the user** until exactly 10 characters are entered.  
   If the input length is not 10, the loop repeats.

2. **If Condition (`if (b == 10)`)**  
   Checks whether the user has entered exactly 10 characters.  
   - If yes → break out of the loop and write to file.  
   - If no → print an error message and prompt again.

3. **fflush(stdout)**  
   Ensures the prompt message `"Enter exactly 10 characters:"` is displayed **immediately**.  
   Without it, the message may stay in the output buffer and only appear after the user presses Enter.

4. **Input Cleanup**  
   If the user presses Enter, the newline `\n` is removed from the input so that it does not count as one of the characters.

---

## ▶️ How to Compile & Run
```bash
gcc homework.c -o homework
./homework
