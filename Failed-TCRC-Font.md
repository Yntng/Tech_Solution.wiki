# 🧹 How to Remove `Tcrcukbd.dll` to Install Fresh TCRC Font

Sometimes, the presence of `Tcrcukbd.dll` in system directories can **block the installation of a new TCRC font**. To resolve this, you need to delete the existing DLL files manually from your system.

> ⚠️ **Warning**: This action involves deleting system files. Ensure you have **admin privileges** and **create a backup or restore point** before proceeding.

---

## 🧭 Steps

1. **Open File Explorer**.

2. Navigate to the following directory:
    ```
    C:\Windows\System32
    ```

3. Search for and **delete** the file:
    ```
    Tcrcukbd.dll
    ```

4. Next, go to the second directory:
    ```
    C:\Windows\SysWOW64
    ```

5. Again, search for and **delete** the file:
    ```
    Tcrcukbd.dll
    ```

---

## 🔁 After Deletion

- **Restart your computer** to apply the changes.
- Try **installing the new TCRC font** again. The installation should now proceed without conflict.

---

