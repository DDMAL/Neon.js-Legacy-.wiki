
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

Preliminary Work
================

This page will overview pros and cons of possible technologies for the client side medieval notation editor, NEON.js.

A primary goal of the Single Interface for Music Score Searching and Analysis (SIMSSA) project is to provide a publically available web application that can perform musical notation editing, recognition, and recognition correction of older musical notation systems. NEON.js is a step in this direction.

## Aruspix to SVG

[[Aruspix|http://www.aruspix.net/project.html]] is a C++ application that, among many other features, performs optical music recognition and offers a viewer and music editor for visualisation of the results. On the back end, _Aruspix_ uses [[libMEI|https://github.com/DDMAL/libmei]] to create and maintain a representation of the transcription that conforms to the Music Encoding Initiative (MEI) 2012 schema.

Given that _Aruspix_ is a desktop application, a client-server architecture is necessary in order to make the editor web accessible. In other words, the javascript editor would have to send score modification information to _Aruspix_ on the server, which would process the request (update the libMEI data structure) and create a response for the client to process.

<table>
	<tr>
		<th width="50%">Pros</th>
		<th width="50%">Cons</th>
	</tr>
	<tr>
		<td>Documented and unit tested code base to build off. Laurent recently modified the system design to make the code less obfuscated.</td>
		<td>Still a complicated code base. Lengthy development time.</td>
	</tr>
	<tr>
		<td>Scalable Vector Graphic (SVG) rendering exists within <i>Aruspix</i> for common music notation. Would have to be modified for medieval notation.</td>
		<td>SVG rendering implementation incomplete even for common music notation. Laurent mentioned in an email that, "I did not update the SVG output format, ... there is no system or layer, for example."</td>
	</tr>
	<tr>
	    <td>Beginning code base for neume editor versus a brand new project.</td>
		<td>Neume editor within <i>Aruspix</i> is still in beginning stages of development.</td>
	</tr>
	<tr>
		<td>In the end, <i>Aruspix</i> will generate a valid MEI document from the maintaned libMEI data structure in memory.</td>
		<td>MEI import/export for medieval notation has not been implemented yet in the <i>Aruspix</i> editor.</td>
	</tr>
	<tr>
		<td></td>
		<td>Each note movement or score modification on the client must be sent back to <i>Aruspix</i> running on the server to do sanity checks, update the data model, and possibly rerender the SVG file to send back to the client. Potential for large latency of a server response.</td>
	</tr>
	<tr>
		<td></td>
		<td>Double the work? Must implement the neume editor within <i>Aruspix</i>, followed by the javascript editor on the web. The problem is that the javascript editor will need sufficient musical knowledge (ie., moving note on the y-axis must snap to valid pitch locations) to operate efficiently. We could implement a musically unaware frontend, responsible only for graphical manipulations, and then send coordinates to the server to do the sanity checks; implemented in this way, the lag will likely become unmanageable.</td>
	</tr>
	<tr>
		<td></td>
		<td>Client-server architecture increases system complexity. Harder to debug.</td>
	</tr>
	<tr>
		<td></td>
		<td>Have to host <i>Aruspix</i> on a server and write a CGI wrapper to receive incoming requests and route them to <i>Aruspix</i>.</td>
	</tr>
</table>

### Javascript SVG Libraries Investigated
* [[jQuery SVG|http://keith-wood.name/svg.html]]
	* (+) Allows groups and group transformations.
	* (+) Allows SVG to be loaded inline or from a file.
	* (-) No click and drag functionality built into the library. Would have to be written from coordinates received from onClick events.
* [[Raphaël|http://raphaeljs.com/]]
	* (+) Easy to use. Fast development.
	* (+) Click and drag functionality. Many animations built in.
	* (-) SVG import not natively available in the library. Open source library available to import SVG ([[raphaël-svg-import|https://github.com/wout/raphael-svg-import]]), but is not complete for our purposes (in README, "TODO: SVG group to Raphaël set conversion"). 
	* (-) Dragging sets (ie., set containing note head and stem) not natively available in the library.
	* (-) Bug? Can not handle nested transformations (translations, rotations, and scalings).

### Known Development Time-sinks
* Developing protocol for sending information between the client and server.
* _Aruspix_ editor MEI import/export.
* Festa dias font clean-up.

## Homebrew Canvas/SVG

<table>
	<tr>
		<th width="50%">Pros</th>
		<th width="50%">Cons</th>
	</tr>
	<tr>
		<td>Starting fresh allows us to design the system from scratch, instead of being constrained by the architecture of <i>Aruspix</i>.</td>
		<td>Time must be allocated for initial system design.</td>
	</tr>
	<tr>
		<td>Development in javascript is arguably faster than development in C++. There are many libraries written in javascript for user interface commands and events (jQuery, etc.)</td>
		<td>Since libMEI is not ported to javascript, import/export MEI to render in the editor would have to be implemented.</td>
	</tr>
    <tr>
        <td>Since all manipulations are done on the client side, fast and almost instantaneous results.</td>
        <td></td>
    </tr>
    <tr>
        <td>Directly available online as a web application.</td>
        <td></td>
    </tr>
	<tr>
		<td>If using SVG, we have a DOM structure which we can easily query using jQuery SVG to form the resulting MEI.</td>
		<td></td>
	</tr>
</table>

### Javascript Canvas/SVG Libraries and Tools Investigated
* [[VexFlow|http://vexflow.com/]]
    * (+) Directly converts internal data structure to HTML5 canvas.
    * (+) Keeps a representation of the musical structures in memory on the client side. Access to both graphical and musical information.
    * (+) Keeps a map of note coordinates to easily figure out what is being clicked on.
    * (+) Source code is modularized well. Would only have to touch a few classes (namely, formatter.js, timesignature.js, stavenote.js, note.js) to remove the time signature information. Or we could leave it as is and take an approach similar to Finale medieval editor and dynamically change the time signature information on the fly as notes are added and changed.
    * (-) Currently only supports common music notation. Would have to fork the github repository and modify for medieval notation. Would have to modify the formatter (rendering engine) to not consider time signature information, 4 staff lines, etc.
* [[Cloud Composer 5|http://www.gregjopa.com/2011/08/html5-cloud-composer-app/]]: a very simple (more proof of concept) editor using VexFlow.
    * (+) A good starting point.
    * (-) By no means complete. A lot is hardcoded since this was a hack implemented in a day at Google’s HTML5 Web App Hackathon event in Chicago, IL.

### Known Development Time-sinks
* Modifying VexFlow data structure and rendering formatter for neumes.
* Converting neume font to .js and using it within VexFlow.
* Import/Export MEI

### On Canvas versus SVG
[[Great article|http://blogs.msdn.com/b/ie/archive/2011/04/22/thoughts-on-when-to-use-canvas-and-svg.aspx]] describing both the technologies and when it's best to use them.

* Use SVG: "graphics model persists" versus Canvas "fire and forget". Use when you need to observe/print whole image, but also need to "drill into the detail". When you want to "include an interactive experience involving hover effects, selection, tabbing between items, and scaling." versus Canvas, which "requires you code your own hit detection using the event object’s mouse coordinates"-("Code can and does exist in the form of graphing libraries to enable specific hit detection on graphs using pixel data").
* Use Canvas: when you require speed but "don’t require retention of what was drawn". If you need to manipulate individual pixels.

Staffless Neume Progress
========================

Here's an update on the progress of Neon.js for staffless neumes:

1. I've updated all of the libraries that Neon.js depends on. The most major change was the newest version of Fabric.js, the HTML canvas drawing library. Many functions and object properties had changed since the version that the Neon.js was using, which was hacked on quickly by the Fabric.js developer to include functionality for grouping drawings on the canvas. Neon.js now uses a more stable release of Fabric.js.

2. Keyboard shortcuts.

3. Glyph opacity changing. This was a feature that was requested every time I presented Neon.js.

4. After scouring google, I could not find a true type font for staffless neumes like those in the St. Gallen manuscript. Therefore, I couldn't extract SVG drawings from a font, like I did for the Liber Usualis, to display on the canvas in Neon.js. From the list of St. Gallen neumes I received from Timothy, I created custom SVG drawings in Adobe Illustrator for many of the neumes. These neume drawings are in a file in the Neon.js repository and can be displayed on the canvas.

5. I've refactored all of the Neon.js source code to use "prototype chaining", which is JavaScript's version of inheritance, to allow code reuse across multiple document types. For example, there exists a neume class at the highest level, which stores basic information such as the bounding box size and position. Pitched neumes inherit from this class and add pitch information to the neume and provides functions to derive the neume name based on the pitches of notes within the neume. Staffless neumes also inherit from this class and provide alternate functions. The same structure exists for other musical elements (e.g., staves, clefs, etc). This structure allows Neon.js to be "easily" (notice the scare quotes … it'll still be a huge job!) extended to edit common Western music notation, should that be the goal in the future.

6. Interface functions such as neumify, ungroup, and head shape change now work for staffless neumes. Since pitch can not be used to derive the neume name in the case of staffless neumes, the vertical position of puncta on the drawing surface determines the melodic movement of notes. Therefore, to draw a Clivis neume, two puncta are inserted with the second lower than the first, and the neumify button is pressed.

While working on displaying and editing the multitude of liquescent neumes in Neon.js, it became obvious that I'm at a point in development where the representation of these neumes in the MEI document needs to be formalized. Looking at the table of St. Gallen neumes, it seems—at least from my understanding—that liquescence is more complicated in staffless neume notation than square-note notation, as there is liquescence of augmented and diminished neumes. The MEI document needs to store this information. As well, Andrew requested that neumes be paired with the corresponding syllables of chant in the MEI document.