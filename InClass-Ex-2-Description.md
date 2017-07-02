**Add to Google & Transform google:**

In this task I tried to align the most recently visited pages page of Google like FB, Github etc. For this I used media query in CSS to align it which calculates the width of the <a> tag.

@media screen and (min-width: 50em) {
  a {
    width: calc(25% - 6px);
  }

  a:nth-of-type(4n) {
    margin-right: 0;
  }
}
I have also used the below style for the anchor tag:
a {
  font-size: 16px;
  display: inline-block;
  margin-bottom: 8px;
  margin-right: 8px;
  position:relative;
  margin-top:2px;
}
![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass2/AddtoGoogle/Output/Recently%20visited%20page.png)

**Rock, Paper, Scissors:**

For this game I have considered that if ComputerChoice < 0.27 then it will be rock, if it is <= 0.65 then it is paper and above it will be Scissors. The computer will ask the user to choose among these 3 and it will give the result basing on its choice. If both are same then its a tie other wise the result will vary basing on the random choice of computer and the .


**Tie Case:**
![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass2/RockPaperScissors/Output/tie%20case.png)

**Scissors wins:**

![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass2/RockPaperScissors/Output/Scissors%20wins.png)

**rock wins:**
![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass2/RockPaperScissors/Output/rock%20wins.png)

**Paper Wins:**

![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass2/RockPaperScissors/Output/Paper%20wins.png)