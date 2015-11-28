### FAQ
1. Error "One of your stones has no name". You haven't got the markdown plugin turned on!
2. The learnstones/slug short cut isn't working. You need to resave the permalinks

###CSS
* wp-content/themes/learnstone_1/style.css is a daughter style?

###Code Blocks
* indenting 4 spaces inserts \<pre>\<code> tags. CSS is the same for \<blockquote> which create a border via css 
* \<code> uses monospace

>.entry-content pre code { font-style: normal; border-width: 1px; /* border-left: 10px; */ padding: 5px; border-style: solid;border-color: #963;

### Receiving student input
* Single line input [input name="thenameoftheinputyouwant"]
* Multi line input [input type=”textarea” name=”thenameoftheinputyouwant” rows=”40” cols=”5”]
* The rows and cols attributes are optional with a default of 5 and 40 respectively.
* If you would like a resizeable textarea, you can add the following to ls_bespoke.css
 
textarea {  resize : both;}
