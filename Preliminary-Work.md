
**(UNDER CONSTRUCTION)**

This page will overview pros and cons of possible technologies for the client side medieval notation editor, NEON.js.

A primary goal of the Single Interface for Music Score Searching and Analysis (SIMSSA) project is to provide a publically available web application that can perform musical notation editing, recognition, and recognition correction of older musical notation systems. NEON.js is a step in this direction.

## Aruspix to SVG

[[Aruspix|http://www.aruspix.net/project.html]] is a C++ application that, among many other features, performs optical music recognition and offers a viewer and music editor for visualisation of the results. On the back end, _Aruspix_ uses [[libMEI|https://github.com/DDMAL/libmei]] to create and maintain a representation of the transcription that conforms to the Music Encoding Initiative (MEI).

Given that _Aruspix_ is a desktop application, a client-server architecture is necessary in order to make the editor web accessible. 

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
		<td></td>
		<td>Each note movement or score modification on the client must be sent back to the <i>Aruspix</i> server to do sanity checks, update the data model, and rerender the SVG file to send back to the client. Potential for large latency of a server response.</td>
	</tr>
	<tr>
		<td></td>
		<td>Double the work? Must implement the neume editor within <i>Aruspix</i>, followed by the javascript editor on the web. The problem is that the javascript editor will need sufficient musical knowledge to operate efficiently. We could implement a musically unaware frontend, responsible only for graphical manipulations, and then send coordinates to the server to do the sanity checks; implemented in this way, the lag will likely become unmanageable.</td>
	</tr>

</table>

### Known Development Time-sinks
* Developing protocol for sending information between the client and server.

### Javascript SVG Libraries Investigated
* [[jQuery SVG|http://keith-wood.name/svg.html]]
	* (+)
	* (-) More for drawing than manipulating (drag, drop, etc.)
* [[Raphaël|http://raphaeljs.com/]]
	* (+) 
	* (-) SVG import not natively available in the library. Open source library available to import SVG ([[raphaël-svg-import|https://github.com/wout/raphael-svg-import]]), but is not complete for our purposes (in README: TODO SVG group to Raphaël set conversion). 
	* (-) Dragging sets (ie., set containing note head and stem) not natively available in the library.

## Homebrew Canvas/SVG

- fonts as .js?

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
		<td></td>
	</tr>
</table>
