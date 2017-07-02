Add to Google & Transform google:

In this task I tried to align the most recently visited pages page of Google like FB, Github etc. For this I used media query in CSS to align it which calculates the width of the <a> tag.

@media screen and (min-width: 50em) {
  a {
    width: calc(25% - 6px);
  }

  a:nth-of-type(4n) {
    margin-right: 0;
  }
}