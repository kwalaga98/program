const display = document.getElementById("display");
const buttons = document.querySelector(".buttons");

let expression = "";

buttons.addEventListener("click", (event) => {
  const button = event.target.closest("button");
  if (!button) return;

  if (button.dataset.value) {
    expression += button.dataset.value;
  }

  if (button.dataset.action === "clear") {
    expression = "";
  }

  if (button.dataset.action === "backspace") {
    expression = expression.slice(0, -1);
  }

  if (button.dataset.action === "calculate") {
    try {
      if (!/^[0-9+\-*/.() ]+$/.test(expression)) {
        throw new Error("Invalid expression");
      }

      expression = String(Function(`"use strict"; return (${expression})`)());
    } catch {
      expression = "";
      display.value = "Error";
      return;
    }
  }

  display.value = expression || "0";
});