I use a combination of a DEVONthink smart rule and [a short AppleScript script](https://github.com/mhucka/devonthink-hacks/blob/main/write-uri-into-comments/run-urial-on-document.applescript) to write the `x-devonthink-item` URI of a DEVONthink Markdown document into the document's Finder comments. The benefit is that when the document is edited or viewed in an application outside of DEVONthink, it is possible to find its record in a DEVONthink database. The script I use is trigged by a DEVONthink Smart Rule that looks like this:

<p align="center">
    <img align="center" width="600px" src="https://github.com/mhucka/urial/raw/main/.graphics/smart-rule-screenshot.png">
<p>

The first part of the Smart Rule action writes the `x-devonthink-item` URI into the Finder comment shown by DEVONthink to the user; the second part is [a short AppleScript script](https://github.com/mhucka/devonthink-hacks/blob/main/write-uri-into-comments/run-urial-on-document.applescript) that invokes [Urial](https://github.com/mhucka/urial). 

The need for both actions is due to how DEVONthink behaves (at least up to version 3.8). When you modify the metadata field called "Finder Comments" in the DEVONthink user interface, it [does not actually write the field value to the macOS file](https://discourse.devontechnologies.com/t/how-can-i-make-finder-comments-added-in-dt-show-up-in-finder-get-info-box/68186) at that point. In fact, it never writes it to the file unless you export the document. Thus, merely updating the comment in DEVONthink is not enough to make it visible outside of DEVONthink, and an additional action is needed.

I wrote [Urial](https://github.com/mhucka/urial) to help with this task. The program intelligently updates URIs in Finder comments rather than blindly replacing the comment text. If you don't want to use Urial, you could accomplish most (or all, if you're really motivated) of the same thing by writing some AppleScript or JavaScript code.
