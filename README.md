# 🌾 Farmer’s Smart Assistant (C++ Project)

A console-based farm management system built in **C++**, designed to help Indian farmers manage daily agricultural activities offline.  
This project manually implements major **Data Structures (without STL)** including:

✔ Linked List  
✔ Stack  
✔ Queue  
✔ Max Heap (Priority Queue)  
✔ Hash Map  
✔ Binary Search Tree  
✔ Graph  
✔ Trie  

All modules are developed using **OOP**, **file handling**, and **exception handling**.

---

## 📌 Features

### 1. **Crop Management (Linked List)**
- Add, search, update, delete crop records  
- Stores season, soil type, yield, and status

### 2. **Irrigation Scheduler (Max Heap)**
- Add irrigation requests by priority  
- Process the most urgent request first  

### 3. **Fertilizer Tracking (Stack + HashMap)**
- Add fertilizer applications  
- Undo last fertilizer used  
- Quick fertilizer suggestions  

### 4. **Yield Management (Binary Search Tree)**
- Insert and search yearly yields  
- View sorted yield records using in-order traversal  

### 5. **Market Analysis (Graph)**
- Displays nearby markets  
- Suggests the most profitable market based on:
  - Distance  
  - Transport cost  
  - Market price  

### 6. **Crop Prediction (Trie)**
- Auto-suggestions based on prefix  
- Useful for spelling help / quick search  

### 7. **Data Persistence**
- All records saved using file handling  
- Data remains available across runs  

---

## 🏗️ Tech Stack

- **Language:** C++  
- **Concepts Used:**  
  - OOP  
  - File Handling  
  - Exception Handling  
  - Manual DSA Implementation (No STL used)  

---

## 📂 Project Structure
/src
|-- linkedlist.cpp
|-- heap.cpp
|-- stack.cpp
|-- hashmap.cpp
|-- bst.cpp
|-- graph.cpp
|-- trie.cpp
|-- main.cpp
/data
|-- crops.txt
|-- irrigation.txt
|-- fertilizer.txt
|-- yields.txt


---

## 🔧 How to Run
g++ main.cpp -o farmer_assistant
./farmer_assistant



---

## 📸 Console Output Highlights

- Main Menu  
- Crop List Display  
- Priority-based irrigation processing  
- Fertilizer history (stack view)  
- Sorted yearly yield (BST traversal)  
- Graph-based market recommendation  
- Trie search suggestions  

---

## 🚀 Future Enhancements

- Add GUI (Qt / Tkinter)  
- Weather prediction via APIs  
- ML-based crop disease detection  
- Multi-language support (Hindi, Punjabi)  
- Cloud data sync  

---

## 📚 References

- C++ Documentation – https://cplusplus.com  
- GeeksforGeeks DSA  
- Bjarne Stroustrup – OOP Principles  

---

## ✔️ Project Completed By  
**Parv Garg**  

---


