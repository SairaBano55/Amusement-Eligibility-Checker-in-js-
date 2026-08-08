# 🎢 Amusement Ride Eligibility Checker | JavaScript Nested Logic

## 📌 Description
This repository features a JavaScript practice script simulating a real-world theme park entrance gate controller. The application takes multiple independent user metrics (Age and Height) using sequence browser prompts, processes the values through a **Nested Conditional Structure**, and logs the user's specific riding category entry rules directly into the terminal window.

---

## ⚡ Key Programming Concepts Applied
* 🔄 **Multi-Input Capturing:** Handling multiple sequential `prompt()` queries concurrently.
* 🔢 **Double Explicit Casting:** Standardizing raw user text streams into float/integers using the `Number()` constructor framework.
* 🔀 **Nested Control Flow Architecture:** Nesting an internal `if-else` verification statement inside an external parental conditional logic block to handle dependent rules.
* 📟 **Contextual Feedback Logging:** Rendering distinct text strings according to the combination of criteria satisfied.

---

## 💻 Source Code

Here is the exact bug-free source code written in this practice file:

```javascript
let age = Number(prompt("Enter Your age to play the game"));
let height = Number(prompt("Enter Your height to play the game"));

if(age >= 18){
    
    if(height >= 4.5){
        console.log("Welcome! You can play the riding Games");
    }
    else{
        console.log("You can't play the riding Games");
    }
}
else{
    console.log("Sorry! You can't play the riding Games");
}
```

---

## 📊 Combined Criteria Evaluation Matrix

The conditional ladder structure filters down entries based on two distinct stages of authorization checks:

| Primary Gate (`age >= 18`) | Secondary Gate (`height >= 4.5`) | Final System Outcome | Interpretation Status |
| :--- | :--- | :--- | :--- |
| ❌ **False** (Under 18) | 🚫 *Skipped automatically* | `"Sorry! You can't play..."` | Rejected on primary criteria |
| ✅ **True** (18 or older) | ❌ **False** (Under 4.5 ft) | `"You can't play the riding..."` | Passed age check; failed height standard |
| ✅ **True** (18 or older) | ✅ **True** (4.5 ft or above) | `"Welcome! You can play..."` | **Access Granted Successfully** 🎉 |

---

## 🖥️ Expected Live Output Simulations

When executing the system controls layout inside a web console:

1. **Scenario A (Age: `20`, Height: `5.2`)**
   ```text
   Welcome! You can play the riding Games
   ```
2. **Scenario B (Age: `22`, Height: `4.1`)**
   ```text
   You can't play the riding Games
   ```
3. **Scenario C (Age: `16`, Height: `5.5`)**
   ```text
   Sorry! You can't play the riding Games
   ```

---

## 🚀 Step-by-Step Execution Guide

1. Since this application calls the window layout object models (`prompt`), it **must be launched within a modern web browser**.
2. Boot any standard browser tab interface.
3. Access your system developer workspace window by striking `F12` (or Right-Click ➡️ **Inspect**).
4. Jump onto the active **Console** layout screen.
5. Copy the raw source script block completely, paste it straight into the input terminal line, and hit **Enter**.
6. Submit answers across both prompt dialog entries sequentially to analyze your program's behavior!

---
<p align="center">
  🚀 <i>Layering conditionals allows you to map out incredibly smart decision algorithms! Keep pushing your boundaries!</i>
</p>

## ✍️ Author
- GitHub: [SairaBano55](https://github.com/SairaBano55)
