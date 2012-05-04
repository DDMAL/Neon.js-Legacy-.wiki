## Meeting (November 28, 2011)

### High Level Requirements
1. Create training (search/musical edition) data
    * neume shape
    * pitch
    * physical position on the page (musical content)
2. Manipulations
    * (CRUD) create, read, update, delete (insert, delete, substitute) -> musical content only
3. Preserve metadata (whatever it reads in and doesn't understand should be passed through)
4. display input (don't have edit functionality) **start here**
    * ie., take liber data and view it in NEON.js
5. As a neume editor,
    * 4 line staff
    * solesmes style notation (square note shapes)
    * qulismas
    * liquescenes
    * clefs
    * (episemata - horizontal and vertical lines not important for now)

### Future Requirements
1. lyrics
2. raw entry (as score editor - intelligent spacing engine)
3. episemata (gravy)
4. <x,y> on neume component

### Other Notes
1. write smartly to allow it to be extensible to common music notation later on, however, must be usable for neumes first of all.
2. currently in MEI, 
<neume>
	<nc> (neume component)
		<note>
		...
		<note>
	</nc>
</neume>
3. straight staff lines (then transform it to page coordinate space - including transformations - when rendering)
    * allow staff lines to be spaced unevenly (bounding box divided by number of lines) when programming make general to allow this
    * allow non-uniform systems (wherever MEI says they are)

### First Steps 
1. modify python script to add element attributes to parent
2. server to serve JSON documents
3. make sure javascript can read the compressed JSON (check that JSON file is decompressed when using jquery .get() through ajax and can still access data)
4. create skeleton editor page on server
* create canvas inside jquery plugin so fabric.js calls are private, import/export JSON functions are public to the extension
5. set up google clojure to modularize javascript code
6. display first system (create algorithm to render staff lines to meet the neumes inside it)
7. convert festadiesa_export.ttf to .svg then import through fabric.js (as individual svg)

## Meeting (December 16, 2011)

### Next steps over the holidays
1. page and staff model
2. draw staves
3. read MEI, construct models, draw staves (scaling factor)
4. Model for neumes
5. Draw neumes on staff
6. read MEI, construct models, draw neumes on staves

### JSON vs. XML
* select neume & change pitch. Get by ID
    * jQuery: $("#_");
    * jSON: walk data structure -> cache?
* delete neume
* add part to compound neume (explode)
* insert neume (compress, headshape)
* insert additionals (bar, episema, dots)