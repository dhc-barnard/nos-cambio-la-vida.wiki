## Editing the file

In order to add Markdown to your narrative, you will need to use a plain text editor (NOT Microsoft Word or Google Docs). You can download [Notepad++](https://notepad-plus-plus.org/downloads/) for Windows for free. You can also use an online plain text editor like [EditPad.org](https://www.editpad.org/). Macs come with [TextEdit](https://support.apple.com/guide/textedit/welcome/mac) pre-installed, but you need to enable plain text once you've opened TextEdit by going to `Format > Make Plain Text`. 


## Saving the file

Save a file for each narrative you edit using the standard Jekyll convention of all lowercase with dashes between words (e.g. `your-title.md`). If it's a long title, use your own judgement to shorten it. The files should always be saved with the extension `.md` which indicates that it is a Markdown file. 

If you use [EditPad.org](https://www.editpad.org/), the file will initially save as a .txt file. After you have downloaded it, simply rename the file, replacing `.txt` with `.md`.

## Metadata

Metadata, in our case, is information about the text that the website builder (Jekyll) uses and displays in a consistent way across the website. This information is not written with Markdown (it uses [YAML](https://yaml.org/) instead), but it is very important to include at the top of each file. Example:

`---`   
`layout: narrative`   
`title: "The Story of a Rose"`  
`author: Rosa Joseph`  
`image: /assets/img/joseph.jpeg`  
`bio: A short statement about the author found at the top of most narratives.`   
`order: 2`  
`---`

The layout should always be `narrative`. Update the image path with the name of the author's image file and the order with the order in which this narrative appears within the collection. Replace the title, author, and bio with information included at the beginning of the text.

## Headings

It is rare that you will need to use a heading in formatting a narrative. If you do need to add a heading, begin with a second-level heading and use the following notation:

`## Heading 2`

If you need to use additional sub-headings, the notation is:

`### Heading 3`  
`#### Heading 4`  
`##### Heading 5`  
`###### Heading 6`   

## Paragraphs

Hit `enter` twice to differentiate between paragraphs. If you only hit `enter` once, there will be no line breaks, and the text will run together. Do not use tabs or any indentation at the beginning of paragraphs. 

## Italics and Bold

The narratives make frequent use of italics. To italicize a word in Markdown use the following notation: `_word_`, which will appear as _word_. Use the same notation for italicizing large portions of text. The first underscore indicates with italics should start, and the second where it should end. 

To bold text use `**word**`, which will appear as **word**.

## Footnotes

To create a footnote, use the following notation: 

`He had just been paid[^fn1]`
   
The footnote itself should then appear at the end of the document:
 
`[^fn1]: Collected his salary`

With each additional footnote within your story, the number should go up one. For example, the next footnote in this story would read:

`she works as a maid[^fn2]`   
`...`  
`[^fn2]: Domestic employee`

## Hyperlinks

To create a hyperlink in markdown use the following notation: `[link text](https://www.link.com)`. For example, `For more information, visit [COPA's website](http://copa.in-ternational/where-we-work/).` will appear as: For more information, visit [COPA's website](http://copa.in-ternational/where-we-work/).

## Images 

To include images in markdown use the following notation: `![alt-text](/assets/img/image-title.jpeg)`. Replace "alt-text" with a short description of the photo to make it accessible to screen readers. The image will not display in your Markdown preview, but we will make sure it displays before final publication. 

## Poetry

To format poetry in this edition, use the following notation:

`- Hold fast to dreams`  
`- For if dreams die`  
`- Life is a broken-winged bird`  
`- That cannot fly.`  

## Block Quotations

To create a block quotation use the following notation:

`>"Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum."` 

This will appear as:

>"Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum."

## Numbered Lists (also called Ordered Lists)

To create a numbered list with Markdown, use the following notation:

`1. Item 1`   
`2. Item 2`  
`3. Item 3`  

Do not indent or add any extra spaces before list items.

## Numbers
Write out numbers below 100, including ordinal numbers. 
e.g. 8th should be eighth


