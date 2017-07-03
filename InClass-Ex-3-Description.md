**In Class 3 exercise is about Pick my Color program**

For this I have used event handlers, predefined functions, Math functions, loops and arrays to build it.
This actually sets the color boxes dynamically as they are added to the add-to-favorite colors section onClick event

function addBox(color) {
    $('#colors').prepend("<div class='item' style='background-color: " + color + ";'><div>");
}
and below function to set the preview color

function setPreviewColor(color) {
    $('.preview').css('background',color);

This is the output of the screen:

![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass3/documentation/ColorPicker%20default%20screen.png)

