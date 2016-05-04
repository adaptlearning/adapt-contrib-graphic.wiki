##Usage  

+ A picture can be worth a thousand words, so use **Graphic** when you need to convey body language or to provide a visual metaphor.  

+ **Graphic** is great for breaking up text-heavy sections of a course and adding visual interest alongside a text component.  

###Layouts
Single or spanned (full width).

###Mobile fall-back
If spanned, it will resize to a single width.  

###Accessibility  
Screen readers don't "read" the pixels in your image, so don’t use the **Graphic** component to deliver textual information. Remember to include alt text for all your images.

##Tips

Here are some techniques for getting the most from **Graphic**:  

+ Don’t add images simply for decoration&mdash;make sure that the images add value to the course.  
+ **Graphic** is intended to display an image. If your course or custom code requires you to leave the image  'src' blank, the normal rules for component completion will still apply. The **Graphic** will be marked as complete when the full component has come into view, even if there is no image to see. This behaviour prevents other dependent plug-ins, such as [**Trickle**](https://github.com/adaptlearning/adapt-contrib-trickle), from freezing while they await a completion event that would otherwise never occur. 