# JSONPath Operators Guide

## **Introduction**  
JSONPath is a query language for JSON data. This guide covers standard operators (RFC 9535) and common extensions.

---

## **Table of Contents**  
1. [Standard Operators](#standard-operators)  
2. [Common Extensions](#common-extensions)  
3. [Examples](#examples)  
4. [Tool Compatibility](#tool-compatibility)  

---

## **Standard Operators**  
| Operator | Description           | Example                  |  
|----------|-----------------------|--------------------------|  
| `$`      | Root node             | `$.store`                |  
| `@`      | Current node          | `?(@.price > 10)`        |  
| `..`     | Recursive descent     | `$..author`              |  
| `*`      | Wildcard              | `$.*`                    |  

---

## **Common Extensions**  
| Function       | Description                         | Example                          |  
|----------------|-------------------------------------|----------------------------------|  
| `contains()`   | Checks array/string membership     | `?(@.roles.contains('admin'))`  |  
| `length()`     | Returns array/string length         | `?(@.roles.length() > 1)`       |  

---

## **Examples**  
### Basic Query  
```jsonpath
$.store.book[?(@.price > 15)].title


**Steps to Convert to PDF/Word:**  
1. Copy the above Markdown into a tool like:  
   - **Google Docs** or **Microsoft Word** (for basic formatting).  
   - **Pandoc** (to convert Markdown to PDF/Word: `pandoc guide.md -o guide.pdf`).  
   - **Obsidian** or **Typora** (for styled Markdown to PDF).  

---

### **2. Visual Diagram**  
Below is a **mind map/flowchart** structure for JSONPath operators. Recreate it using tools like [draw.io](https://draw.io), [Miro](https://miro.com), or **Lucidchart**:  

#### **Mind Map Structure**  


#### **Flowchart Example**  
```mermaid
graph TD
  A[JSONPath Operators] --> B[Standard]
  A --> C[Extensions]
  B --> D[$ - Root]
  B --> E[@ - Current Node]
  B --> F[.. - Recursive]
  C --> G[contains()]
  C --> H[length()]
  C --> I[in]