# hw04-grade
grade.js - grade for a score from 0 to 100
// grade.js - grade for a score from 0 to 100
/*const score = 87;
let grade;

if (score >= 91) {
  grade = "A";*/
const score = 100;
let grade;

if (score >= 91) {
  grade = "A";
} else if (score >= 81) {
  grade = "B";
} else if (score >= 71) {
  grade = "C";
} else if (score >= 61) {
  grade = "D";
} else if (score >= 51) {
  grade = "E";
} else {
  grade = "F";
}

const status = score >= 51 ? "passed" : "not passed";

console.log(`Score: ${score}, Grade: ${grade} (${status})`);

switch (grade) {
  case "A":
    console.log("Excellent work!");
    break;
  case "B":
    console.log("Very good!");
    break;
  case "C":
    console.log("Good job!");
    break;
  case "D":
    console.log("Satisfactory.");
    break;
  case "E":
    console.log("Barely passed.");
    break;
  case "F":
    console.log("Failed. Try again.");
    break;
  default:

  terminal
  ------------
  PS D:\LAMARA\10X\10xdav4> node grade.js
Score: 87, Grade: B (passed)
Very good!
PS D:\LAMARA\10X\10xdav4> node grade.js
Score: 0, Grade: F (not passed)
Failed. Try again.
PS D:\LAMARA\10X\10xdav4> node grade.js
Score: 50, Grade: F (not passed)
Failed. Try again.
PS D:\LAMARA\10X\10xdav4> node grade.js
Score: 51, Grade: E (passed)
Barely passed.
PS D:\LAMARA\10X\10xdav4> node grade.js
Score: 91, Grade: A (passed)
Excellent work!
PS D:\LAMARA\10X\10xdav4> node grade.js
Score: 100, Grade: A (passed)
Excellent work!
PS D:\LAMARA\10X\10xdav4> PS D:\LAMARA\10X\10xdav4> node grade.js
>> Score: 87, Grade: B (passed)
>> Very good!
>> PS D:\LAMARA\10X\10xdav4> node grade.js
>> Score: 0, Grade: F (not passed)
>> Failed. Try again.
>> PS D:\LAMARA\10X\10xdav4> node grade.js
>> Score: 50, Grade: F (not passed)
>> Failed. Try again.
>> PS D:\LAMARA\10X\10xdav4> node grade.js
>> Score: 51, Grade: E (passed)
>> Barely passed.
>> PS D:\LAMARA\10X\10xdav4> node grade.js
>> Score: 91, Grade: A (passed)
>> Excellent work!
>> PS D:\LAMARA\10X\10xdav4> node grade.js
>> Score: 100, Grade: A (passed)
>> Excellent work!
  
    console.log("Invalid grade.");
    break;
}
