The goal of this page is to have a unambiguous, tidy and understandable code.

### Use of GitHub
* Commits should be written in English and on the form: "#ISSUENR : commit-message".
    * All commits should be linked to an issue.
* We should have a Development-branch for each project, that merges with **Master** when the project is closed.
* Issues/Features gets their own branches to be merged with the current Development-branch when they are finished.
* All issues should get a closing comment that sums up the issue when they are closed.


### **1. Language**
* **Code** should be written in English.
* **Comments** can we written in English or Norwegian, but without "æøå".
* **Indentation** should be made with "TAB", not four spaces.

### **2. Statements**
There must be no more than one statement per line.


```java
argv++;     //Like this
argv--;


argv ++; argv--; //Avoid this
```

### **3. Naming Conventions**

#### **Variable names**:
Must be descriptive. For example:

```java
af = 500 // Gives you little information
annualFee = 500 // Explains the variable
```

#### **Classes and Interfaces:** 
Should consist 
Should consist of nouns that begin with uppercase letters and otherwise have lowercase letters. For example:

```java
class Raster;
class ImageSprite;

interface RasterDelegate;
interface Storing;
```

##### **Methods:** 
Should consist of verbs. The first letter is always small, then lowercase on the rest, except the first letter of each new word, which is uppercase. 

```java
run();
runFast();
getBackground();
```

### **4. Small functions:**
Functions should be small. If a function gets too big, it should probrably be divided into several smaller functions. Might be useful for code reuse.

### **5. Brackets:**
The first bracket, "{", should be on the end of the same line as the declaration of the method.
The ending bracket. "}", should be on a separate line. For example:

*Correct*:
```java
while True{
    doSomething();
}
```

*Wrong*:
```java
while True
{
    doSomething();
}
```

#### **6. Give logical operators space:**
As whitespace often is irrelevant in programming, give logical operators space to make them more readable.


```java
// Correct
for (int i = 0; i < 5; i++) {
    a += c + d;
}
 
// Avoid
for(int i=0;i<5;i++) {
    a+=c+d;
}
```
