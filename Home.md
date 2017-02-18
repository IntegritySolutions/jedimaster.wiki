# Welcome #
We here at Integrity Solutions are very excited that you have decided to come on-board with our project! We are looking forward to working with you and receiving the benefits of your insight and skills.

Our goal is for this project to be beneficial to all involved. We believe in treating others with the utmost respect and expect the same from everyone who participates in this project. We have some rules that we expect everyone to follow, with penalties for those who do not. These are discussed in the section titled "Rules of Conduct." 

Our aim is to create high quality products that will be extremely useful for our end users. To this end, we have coding requirements that need to be followed. Following these coding requirements will also help each of us to follow the Rules of Conduct, as our coding requirements also call for respect for others. See the section titled "Coding Standards" for more information.

## Rules of Conduct ##
- Treat others with respect at all times
- Be professional in all you do
- No swearing
- Be considerate
- Be honest

That's it. Those are our rules of conduct. Easy enough, right? ;-)

## Coding Standards ##
We believe in **always** giving credit where credit is due. To this end, we ask that you place a JavaDoc comment block above any function that you create with an `@author` tag and provide your name and the date you created the function in parenthesis. Example:

```java
    /**
     * @author John Dough (February 17, 2017)
     */
```
Following with the above, if you modify someone else's code, please leave their `@author` tag in place and add your own `@author` tag below it, with the modification date in parenthesis. Example:
```java
    /**
     * @author John Dough (February 17, 2017)
     * @author Jane Dough (Modified: February 19, 2017)
     */
```
For non-JavaDoc comments, just leave off the at (@) character, but still place your name and the creation or modification date above your code. (This is *not* a requirement)

For all code, and I can't emphasize this enough, **COMMENT, COMMENT, COMMENT**. There is no such thing as too many comments. I've spent numerous hours in the past trying to figure out just what I was thinking when I've looked at code I wrote days, weeks, months or years earlier. Comments help us to understand what we did, why we did and how it works. Comments will be much appreciated in the future while we are maintaining, fixing or updating the code.

When it comes to comments, you have options. Obviously, if you are only putting a short comment at the end of a line of code, you will use the single line comment:
```java
    int x = 0; // Initializing a counter.
```
If you are commenting on a construct before the code you are commenting on, you have two choices, depending upon your coding style:
```java
    // This is one option for a multi-line
    //+ comment using the single-line comment
    //+ tokens. This is option one (1).
```
or:
```java
    /* This is the other option for a multi-
     * line comment using the multi-line
     * comment tokens. This is option two (2).
     */
```
Either of these comment styles are valid. I tend toward the first option, but occasionally use the second, though that's rare.

Another thing to comment is debugging code. I tend to be a little extravagant when commenting these blocks of code and do the following:
```java
    ////////////////////////////////////////////////////////
    // DEBUGGING CODE: Remove before release build.       //
    ////////////////////////////////////////////////////////
    // Loop through the provided arguments...             //
    for ( int x = 0; x < args.length; x++ ) {             //
        // Print their values to the standard output.     //
        System.out.println("args[" + x + "]: " + args[x]);//
    }                                                     //
    ////////////////////////////////////////////////////////
    // END DEBUGGING CODE.                                //
    ////////////////////////////////////////////////////////
```
This type of commenting, as I said, is a bit extravagant, but it's how I do it so that I know all of the debugging code to remove before a release build. This is **not** *required*, however, you will need to do something to set apart any debugging code that you create, marking its beginning and end, so that it can be fully removed prior to a release build. This example is even a little simplified, because I usually put comments as to what the debugging code is doing and why in the "header" section of the debugging code comments.

Another valid way of marking debugging code would be:
```java
    // DEBUGGING CODE:
    // Loop through the provided arguments...
    for ( int x = 0; x < args.length; x++ ) {
        // Print their values to the standard output. 
        System.out.println("args[" + x + "]: " + args[x]);
    }
    // END DEBUGGING CODE
```
Notice that this still marks the beginning and end of the debugging code block. Any method you choose to mark your debugging code will suffice, we just ask that you be consistent.

For **all** classes, fields, functions, methods, constructors and destructors, we require JavaDoc comments that are useful and descriptive for what they are commenting. This applies to our Rules of Conduct, being professional and respectful. By creating quality JavaDoc comments, you are helping the rest of the team to be able to understand what you are doing, why you are doing it and how they can use what you created. For example:
```java
    /**
     * <strong>Element Position in Segment</strong> <em>Data Element:</em> 722
     * <p>
     * <em>Required Length:</em> 1 Character (2 max)<br>
     * <em>Element Style:</em> Numerical, Zero-filled<br>
     * <em>Usage:</em> <strong>Mandatory</strong>
     * <p>
     * This is used to indicate the <em>relative</em> position of the data 
     * element in error in this data segment. The count starts with 1 for the 
     * data element <strong>immediately following</strong> the segment ID. This 
     * value is 0 for an error in the segment ID.
     */
    private Integer AK401;   // Element Position in Segment
```
This example is for the AK401 field of the AK4 Segment of a Functional Acknowledgment (997) EDI document transmission. This JavaDoc comment block describes everything about the AK401 field and the data that it stores, which looks like this in the JavaDoc:
![AK401 Field Detail JavaDoc](https://github.com/IntegritySolutions/jedimaster/blob/master/AK401FieldDetail.png)
From this documentation, another developer can determine that the field has a maximum of two (2) characters length requirement and that one (1) character is required, so the field may not be empty. Furthermore, another developer can know that this field's data is numerical and can be converted to or from a zero-filled string. Also, they know that the data in this field is mandatory, therefore there must be data present. That developer can also gain an understanding of the data that is in that field and what it means by the detailed description of that data. Because of the detailed description, a developer will know that if this field's value is zero (0), an error was discovered in the original transmission.

Here is the JavaDoc comment for the AK4 Segment class:
```java
    /**
     * <table border="0" summary="">
     *  <tr>
     *      <td align="right"><strong>Segment:</strong></td>
     *      <td>AK4 Data Element Note</td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Position:</strong></td>
     *      <td>050</td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Loop:</strong></td>
     *      <td>AK4 : Optional</td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Level:</strong></td>
     *      <td> &nbsp; </td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Usage:</strong></td>
     *      <td>Optional</td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Max Use:</strong></td>
     *      <td>99</td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Purpose:</strong></td>
     *      <td>To report errors in a data element and identify the location of the
     *          data element</td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Syntax Notes:</strong></td>
     *      <td> &nbsp; </td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Semantic Notes:</strong></td>
     *      <td> &nbsp; </td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Comments:</strong></td>
     *      <td> &nbsp; </td>
     *  </tr>
     *  <tr>
     *      <td align="right"><strong>Notes:</strong></td>
     *      <td bgcolor="LightGrey">AK4*2*0235*7@</td>
     *  </tr>
     * </table>
     * <p align="center"><strong><em>Data Element Summary</em></strong></p>
     * <table summary="Data Element Summary" border="0">
     *  <tr>
     *      <th>Ref. Des.</th>
     *      <th>Data Element</th>
     *      <th>Name</th>
     *      <th>Attributes</th>
     *  </tr>
     *  <tr>
     *      <td><strong>AK401</strong></td>
     *      <td><strong>722</strong></td>
     *      <td><strong>Element Position in Segment</strong></td>
     *      <td><strong>M &nbsp; N0 1/2</strong></td>
     *  </tr>
     *  <tr>
     *      <td> &nbsp; </td>
     *      <td> &nbsp; </td>
     *      <td>This is used to indicate the relative position of the data element 
     *          in error in this data segment. The count start with 1 for the data
     *          element immediately following the segment ID. This value is 0 for an
     *          error in the segment ID.</td>
     *      <td> &nbsp; </td>
     *  </tr>
     *  <tr>
     *      <td><strong>AK402</strong></td>
     *      <td><strong>725</strong></td>
     *      <td><strong>Data Element Reference Number</strong></td>
     *      <td><strong>O &nbsp; N0 1/4</strong></td>
     *  </tr>
     *  <tr>
     *      <td> &nbsp; </td>
     *      <td> &nbsp; </td>
     *      <td>Reference number used to locate the Data Element Dictionary.</td>
     *      <td> &nbsp; </td>
     *  </tr>
     *  <tr>
     *      <td><strong>AK403</strong></td>
     *      <td><strong>723</strong></td>
     *      <td><strong>Data Element Sytax Error Code</strong></td>
     *      <td><strong>M &nbsp; ID 1/3</strong></td>
     *  </tr>
     *  <tr>
     *      <td> &nbsp; </td>
     *      <td> &nbsp; </td>
     *      <td>Code indicating the error found after syntax edits of a data element
     *          <ol>
     *              <li> Mandatory data element missing</li>
     *              <li> Conditional required data element missing</li>
     *              <li> Too many data elements</li>
     *              <li> Data element too short</li>
     *              <li> Data element too long</li>
     *              <li> Invalid character in data element</li>
     *              <li> Invalid code value</li>
     *              <li> Invalid Date</li>
     *              <li> Invalid Time</li>
     *              <li>Exclusion Condition Violated</li>
     *          </ol></td>
     *      <td> &nbsp; </td>
     *  </tr>
     *  <tr>
     *      <td><strong>AK404</strong></td>
     *      <td><strong>724</strong></td>
     *      <td><strong>Copy of Bad Data Element</strong></td>
     *      <td><strong>O &nbsp; AN 1/99</strong></td>
     *  </tr>
     *  <tr>
     *      <td> &nbsp; </td>
     *      <td> &nbsp; </td>
     *      <td>This is a copy of the data element in error</td>
     *      <td> &nbsp; </td>
     *  </tr>
     * </table>
     * @version <strong><em>Reference:</em></strong> CAT997MULTIPLEVERSIONS.TXT 
     *          (003020) Dated: June 29, 2009
     *
     * @author Sean Carrick
     * @version <strong><em>Program:</em></strong> 0.5.0
     * @since 0.5.0
     */
    public class DataElementNote {
        // Class member fields and functionality goes here.
    }
```
What you see above is rendered as the following once it has been compiled with `javadoc`:

![AK4Segment Class JavaDoc Screenshot](https://github.com/IntegritySolutions/jedimaster/blob/master/AK4Segment-JavaDoc.png)

As you can see, this provides great detail about the `AK4Segment` class as a whole. This documentation is styled after the reference documents we use to understand the various elements, segments and data of an EDI transmission. By having this as our JavaDoc comment block, we don't need to leave the comfort of the IDE to look at the reference documentation, as it pops up inline in the IDE.

## Conclusion ##
Following our Rules of Conduct and Coding Standards, everyone will have an enjoyable time working together to create tomorrow's best EDI/ERMS application. Furthermore, by giving respect to one another, we are garnering that same respect for ourselves.

Now that all of this rigmarole is out of the way, **let's have some fun coding!**