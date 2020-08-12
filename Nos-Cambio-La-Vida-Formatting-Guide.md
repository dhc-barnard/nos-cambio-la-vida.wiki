
## Saving the file

Save a file for each narrative you edit using the standard Jekyll convention of all lowercase with dashes between words (e.g. `your-title.md`). If it's a long title, use your own judgement to shorten it. The files should always be saved with the extension `.md` which indicates that it is a Markdown file. 

## Metadata

Metadata, in our case, is information about the text that the website builder (Jekyll) uses and displays in a consistent way across the website. This information is not written with Markdown (it uses [YAML](https://yaml.org/) instead), but it is very important to include at the top of each file. Example:

`---`   
`layout: narrative`   
`title: "The Story of a Rose"`  
`author: Rosa Joseph`  
`---`

The layout should always be `narrative`. Replace the title and author with information from the narrative.

## Biographical Note

Each autobiographical narrative begins with information about the author that is important to retain in this translated, digital edition. Example:

`## Biographical Note`

_`Pedro Luis Novas Firsen (1985) Batey Bombita, Barahona. He attends university. Has two children. He currently works as a substitute teacher in his community.`_
 

## Horizontal Lines (also known as Horizontal Rules)

Add a horizontal line `---` before and after the biographical note. Example:

`---`  
`## Biographical Note`

_`Pedro Luis Novas Firsen (1985) Batey Bombita, Barahona. He attends university. Has two children. He currently works as a substitute teacher in his community.`_  
`---`

## Headings

It is rare that you will need to use a heading in formatting a narrative. If you do need to add a heading, begin with a second-level heading and use the following notation:

`## Heading 2`

If you need to use additional sub-headings, the notation is:

`### Heading 3`  
`#### Heading 4`  
`##### Heading 5`  
`###### Heading 6`   

## Italics and Bold

The narratives make frequent use of italics. To italicize a word in Markdown use the following notation: `_word_`, which will appear as _word_. Use the same notation for italicizing large portions of text, for example, like in the biographical note section. The first underscore indicates with italics should start, and the second where it should end. 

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


## Poetry

To format poetry in this edition, use the following notation:

`- Hold fast to dreams`  
`- For if dreams die`  
`- Life is a broken-winged bird`  
`- That cannot fly.`  

## Paragraphs

Hit `enter` twice to differentiate between paragraphs. If you only hit `enter` once, there will be no line breaks, and the text will run together. Do not use tabs or any indentation at the beginning of paragraphs. 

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


