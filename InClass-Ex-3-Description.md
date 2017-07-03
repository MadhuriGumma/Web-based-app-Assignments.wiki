**In Class 3 exercise is about Pick my Color program**

For this I have used event handlers, predefined functions, Math functions, loops and arrays to build it.
This actually sets the color boxes dynamically as they are added to the add-to-favorite colors section onClick event

function addBox(color) {
    $('#colors').prepend("<div class='item' style='background-color: " + color + ";'><div>");
}

and below function to set the preview color

function setPreviewColor(color) {
    $('.preview').css('background',color);


This is the output of the above functions:

![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass3/documentation/ColorPicker%20default%20screen.png)

OnLoad() Function:

$(document).ready(function () {
    var randColor = colors[Math.ceil(Math.random()* colors.length)];
    $('.preview').css('background',randColor);
    $.each(colors,function(index,col){
        addBox(col);
    })
})

Which actually sets random color to preview box, and all the colors in array are set into the boxes
![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass3/documentation/Color%20code%20displayed.png)

OnKeyUp event:

This will set the color in the input text color to preview box

$(document).on('keyup','#color',(function () {
    var textColor = $(this).val();
    setPreviewColor(textColor);
}))
![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass3/documentation/onKeyUp%20event.png)

onClick add it to favorite colors box:

$(document).on('click','#add-to-favorite',(function () {
    var textColor = $('#color').val();
   addBox(textColor);
   $('#color').val(' ')
})) 

![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass3/documentation/onClick%20Color%20added.png)

OnClick or onHover event:

$(document).on('click','.item',function () {
    var textColor = $(this).css('background-color');
    setPreviewColor(textColor);
    alert(textColor);
})

$(document).on('mouseover','.item',function () {
    var textColor = $(this).css('background-color');
    setPreviewColor(textColor);
    alert(textColor);
})

This will give the color code and set color in preview box on hovering and on clicking

![](https://github.com/MadhuriGumma/Web-based-app-Assignments/blob/master/InClass3/documentation/Color%20displayed%20onhover%20or%20onclick.png)

