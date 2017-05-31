
Installations and Instructions
==============================

**N**eume **E**ditor **ON**line.

Neon.js is a browser-based music notation editor written in JavaScript. The editor can be used to manipulate digitally encoded early musical scores in square-note notation.

Requirements
------------

 * tornado (pip install tornado)
 * python bindings of the experimental-meisolesmes branch of libmei (https://github.com/DDMAL/libmei)

Running the server
------------------

    cp conf.py{.dist,}
    # edit conf.py and set MEI_DIRECTORY somewhere writable
    python server.py [port]

Visit the web application at http://localhost:8080

Development
-----------

Documentation is provided by jsdoc-toolkit: http://code.google.com/p/jsdoc-toolkit/

Build docs with (java required)

    make doc

Tests
-----

We're using qunit for tests. Load ```test/neontest.html``` in a browser to run them

To run server tests, install [python-nose](https://github.com/nose-devs/nose) and run `nosetests`


Meetings
========

## Meeting (November 28, 2011)

### High Level Requirements
1. Create training (search/musical edition) data
    * Neume shape
    * Pitch
    * Physical position on the page (musical content)
2. Manipulations
    * (CRUD) create, read, update, delete (insert, delete, substitute) -> musical content only
3. Preserve metadata (whatever it reads in and doesn't understand should be passed through)
4. Display input (don't have edit functionality) **start here**
    * ie., take liber data and view it in Neon.js
5. As a neume editor,
    * 4 line staff
    * Solesmes style notation (square-note notation)
    * Quilismas
    * Liquescence
    * Clefs
    * Episemata: horizontal and vertical lines not important for now

### Future Requirements
1. Lyrics
2. Raw entry (as score editor - intelligent spacing engine)
3. Episemata (gravy)
4. <x,y> on neume component

### Other Notes
1. Design code intelligently to allow it to be extensible to common music notation later on; however, must be usable for editing neume notation first and foremost.
2. Currently in MEI, 
<neume>
	<nc> (neume component)
		<note>
		...
		<note>
	</nc>
</neume>
3. Straight staff lines (then transform it to page coordinate space - including transformations - when rendering)
    * allow staff lines to be spaced unevenly (bounding box divided by number of lines) when programming make general to allow this
    * allow non-uniform systems (wherever MEI says they are)

### First Steps 
1. Modify python script to add element attributes to parent
2. Server to serve JSON documents
3. Make sure javascript can read the compressed JSON (check that JSON file is decompressed when using jquery .get() through ajax and can still access data)
4. Create skeleton editor page on server
* Create canvas inside jquery plugin so fabric.js calls are private, import/export JSON functions are public to the extension
5. Set up google closure to modularize javascript code
6. Display first system (create algorithm to render staff lines to meet the neumes inside it)
7. Convert festadiesa_export.ttf to .svg then import through fabric.js (as individual SVG images)

## Meeting (December 16, 2011)

### Next steps over the holidays
1. Page and staff model
2. Draw staves
3. Read MEI, construct models, draw staves (scaling factor)
4. Model for neumes
5. Draw neumes on staff
6. Read MEI, construct models, draw neumes on staves

### JSON vs. XML
* Select neume & change pitch. Get by ID
    * jQuery: $("#_");
    * jSON: walk data structure -> cache?
* Delete neume
* Add part to compound neume (explode)
* Insert neume (compress, headshape)
* Insert additionals (bar, episema, dots)