
# XML Practical Worksheet

CSIT248 - Web Technologies
Module V - XML

## Student Information

- Name: Komronbek Rustamov
- Enrolment number: A85204925063

## Exercise 1 - Well-formed XML

| Line | Error | Rule |
|------|-------|------|
| 2 | Missing quotes around CSIT248 | Attribute values must be quoted |
| 3 | Name and name tags do not match | XML is case-sensitive |
| 4 | Missing closing marks tag | All opened tags must be closed |
| 5 | Incorrect nesting of name and city | Elements must be properly nested |
| 8 | Two class elements | XML must have one root element |

The line numbers refer to the original example with one student per line.

## Exercise 2 - Elements and Attributes

XML does not allow two attributes with the same name
inside one element. Child elements can repeat, so
multiple email addresses can be stored using email elements.

Entities and CDATA allow special characters to be
included in XML text. Both rule elements in scratch.xml
represent the same text.

## Exercise 3 - DTD Validation

The four missing values in the internal DTD are:

- +
- ?
- ID
- #REQUIRED

### Validation Results

| Change | Well-formed | Valid | Error |
|--------|-------------|-------|-------|
| City before name | Yes | No | Incorrect element order |
| Remove Timur's roll | Yes | No | Required attribute missing |
| Change Ravi's roll to r1 | Yes | No | Duplicate ID |
| Change Dilnoza's roll to 3 | Yes | No | Invalid ID value |
| Give Ravi two emails | Yes | No | Only one email allowed |
| Change marks to abc | Yes | Yes | No error |
| Remove closing marks tag | No | No | Mismatched tags |

These results use the original DTD with email?.

The marks element accepts text because it uses #PCDATA,
so the value abc is valid according to this DTD.

To allow multiple emails, email? was changed to email*.

## Exercise 4 - CSS

CSS is used to display each student on a separate line,
make names bold and display marks in crimson.

The roll number can be displayed using attr(roll).
A visual heading can be added using generated content.

CSS cannot dynamically sort students by marks or create
new HTML table elements from the XML data.

## Exercise 5 - XSLT

The three missing values are:

- match="/"
- select="class/student"
- select="marks"

### Questions

1. The initial transformation displays four students
   in their original file order.

2. xsl:value-of displays only the first selected name,
   which is Asha.

3. Removing @ from @roll makes the Roll column empty
   because roll is an attribute, not a child element.

4. Text sorting places 100 first because it compares
   characters instead of numeric values. Numeric sorting
   in descending order gives 100, 82, 48, 35.

5. xsl:if adds (T) after the names of students from
   Tashkent.

6. xsl:choose calculates the result:
   - 75 and above: Distinction
   - 40 to 74: Pass
   - Below 40: Fail

7. Swapping the two xsl:when conditions causes Asha
   and Dilnoza to receive Pass instead of Distinction
   because the first matching condition is executed.

## Exercise 6 - Adding a Student

A fifth student is added with the following information:

- Roll: r5
- Name: Komronbek Rustamov
- City: Tashkent
- Marks: 75

The XML remains valid because the DTD allows one or
more students and the email element is optional.

The new student appears in the third data row after
sorting and receives Distinction.

The DTD and XSLT do not require any changes because
they already support multiple students.

## Final Results

| Roll | Name | Marks | Result |
|------|------|-------|--------|
| r3 | Dilnoza (T) | 100 | Distinction |
| r1 | Asha (T) | 82 | Distinction |
| r5 | Komronbek Rustamov (T) | 75 | Distinction |
| r4 | Timur | 48 | Pass |
| r2 | Ravi | 35 | Fail |

## Project Files

- students.xml - Student information
- scratch.xml - Elements and attributes
- students.dtd - XML validation rules
- students.css - XML styling
- students.xsl - XSLT transformation
- out.html - Generated HTML table
- index.html - GitHub Pages website

## How to Run

Validate XML:

    xmllint --noout students.xml
    xmllint --noout scratch.xml
    xmllint --noout --valid students.xml

Generate HTML:

    xsltproc students.xsl students.xml > out.html

## GitHub Pages

https://kamronr7.github.io/xml-lab/
