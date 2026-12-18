# Product of Array Except Self – Java

## 📌 Project Overview

This Java program solves the **Product of Array Except Self** problem.

Given an integer array, the program returns a new array where each element contains the product of all elements in the original array except the element at the current index.

**Important:** The solution does not use the division operator.

## 💡 Example

**Input:**
```text
arr = [1, 2, 3, 4]
```

**Output:**
```text
[24, 12, 8, 6]
```

**Explanation:**
- Index 0: 2 × 3 × 4 = 24
- Index 1: 1 × 3 × 4 = 12
- Index 2: 1 × 2 × 4 = 8
- Index 3: 1 × 2 × 3 = 6

## ⚙️ Approach

The solution uses the **Prefix and Suffix Product** technique.

1. Initialize a result array.
2. Traverse from left to right and store prefix products.
3. Traverse from right to left and multiply each position by its suffix product.
4. Return the result array.

## 🛠️ Technologies Used

- Java
- Arrays
- Loops
- Prefix Product
- Suffix Product

## ⏱️ Time and Space Complexity

- **Time Complexity:** O(n)
- **Extra Space Complexity:** O(1), excluding the output array.

## ▶️ How to Run

**1. Clone the repository**
```bash
git clone <your-repository-url>
```

**2. Navigate to the project folder**
```bash
cd ProductExceptSelf
```

**3. Compile the Java program**
```bash
javac ProductExceptSelf.java
```

**4. Run the program**
```bash
java ProductExceptSelf
```

## 🎯 Key Learning Outcomes

- Understanding prefix and suffix techniques.
- Solving array problems efficiently.
- Avoiding division operations.
- Improving problem-solving and optimization skills.

## 👨‍💻 Author

Java Full Stack Learner

**Problem:** Product of Array Except Self

**Language:** Java
