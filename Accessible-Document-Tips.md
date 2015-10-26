Often times websites contain content that is not purely HTML or CSS. Sometimes digital documents must be distributed on a website in Adobe PDF, Microsoft Word, or other proprietary format. In these cases, while the content is not HTML-based, an effort can still be made to create content that is accessible.

## Creating Accessible Documents from a Word Processing Application

When using a Word Processing application such as Microsoft Word, we recommend that the content author attempt to make use of [styles or headings within your documents](http://www.wikihow.com/Use-Styles-in-Word-Processing).

While a Word Processing application may seem like a simple tool, serious study must be undertaken to fully learn its appropriate use.

For example, content authors will often bold text to be seen as headings or use tables as a means to create fake visual columns within content&mdash;these are workflows that are to be avoided as they lead to inaccessible documents.

A comprehensive walk-through of creating accessible digital documents is beyond the scope of this document but there are numerous examples available online. For general tips, view a [slideshow presentation](http://2011.rmll.info/IMG/odp/CreatingAccessibleDocuments_CStrobbe_RMLL_20110713.odp) by the [AEGIS Project - Open Accessibility Everywhere](http://www.aegis-project.eu/) group.

## Creating a PDF from a Digital Document

### Microsoft Office to PDF Workflow

For Office 2000-2003, 2007: either use Adode Acrobat or the Microsoft PDF add-in for Word to convert document to PDF.

For Office 2010/2013/2016: 32-bit alone, or 32-bit with Acrobat X, XI, or DC add-in (on 32-bit or 64-bit Windows)

1. In Office 2010/2013/2016, use the Check Accessibility tool found in the menu: File > Info > Check For Issues > Check Accessibility. Then resolve any errors or warnings provided by Word.
2. Acrobat ribbon > Preferences > Settings tab:
  a. check _Enable Accessibility and Reflow with Tagged PDF_
  b. check _Enable Advanced Tagging_ (in Word 2010, this setting is on the Word tab)
  c. Advanced Settings button > Font section >
    i. Check + set _Subset Embedded Fonts When Percent ..._ = 1%
    ii. empty the _Never Embed_ list
3. Acrobat ribbon > Create PDF
4. Acrobat Pro > Tools > Action Wizard > Make Accessible Wizard > "Set Open Options" and "Set Tab Order Property"
5. For PDF/UA compliance (or a more accessible file), add a Document tag as the root element above _Sect_, fix remaining issues flip the PDF/UA identifier (using Acrobat Pro).

### PowerPoint to PDF workflow

1. Get your _master_ slides perfect first (or use an accessible base PowerPower pre-existing template) for reading order and alternative text (see notes section of this page for David's recipe).
2. Run _Office 2010/2013/2016 Windows Accessibility Checker_ using File > Info > Prepare for Sharing > Check Accessibility..._. Resolve any errors, warnings and tips.
3. Export to _PDF_ using File > Save & Send.
  a. In PowerPoint 2013/2016 this is the Create PDF/XPS button.
  b. Under Options uncheck Bitmap and check Accessibility.
4. Test with _Acrobat Pro Full Accessibility Checker_.

### Adobe InDesign to PDF workflow

Adobe InDesign supports PDF tags subset. To maximize accessibility:

1. Add alt text/figures to images using Object > Object Export Options
2. Add tags to styles using Paragraph Styles > Export Tagging
3. Anchor images in the text flow
4. Use the Articles panel to define content order
5. Use bookmarks, table of contents, hyperlinks and cross-references as needed
6. Add Document Title to File info
7. export using the following options:
  1. Creative Suite 5.5: PDF interactive, Buttons and Media = include All, check Create Tagged PDF
  2. Creative Suite 6 and Creative Cloud:
    i. If your document contains forms, buttons, audio, video or animation then follow this workflow:

      1. File > Export > Save As Type: PDF interactive, Forms and Media = include All, check Create Tagged PDF, check use Structure for Tab Order.

    ii. Else, use File > Export > Save as Type "Adobe PDF (Print)" and check: Create Tagged PDF, check Books, check Hyperlinks, with Advanced > Subset Fonts when Percent of Characters Used is Less Than 0%.

    iii. Options (i) and (ii) differ in that (i) gives many more settings unrelated to accessibility, and still offers bookmarks and/or hyperlinks if you need them. The tradeoff is only that you will loose the functionality (though optionally not the appearance) of any interactive elements.

Then within Acrobat Pro take this PDF and use an _Action Wizard_ to perform the following tasks:

1. Pages pane > all > Page Properties > Tab Order = Use Document Structure
2. File > Properties > Advanced > Language
3. File > Properties > Initial Vie > Show Document Title
4. run Accessibility > Full Check

### Adobe Illustrator to PDF Workflow

There is no alternative text or other such structures for accessibility, but:

1. Group items into objects that would deserve to be one figure.
2. File > File Info > Document Title
3. File > Save As > Save as Type = Adobe PDF, select Save
  1. set Adobe Preset = High Quality Print
  2. set Advanced > Subset Fonts When Percent of Characters use is Less Than = 0%
  3. choose the Save PDF button.

Then perform all other PDF creation steps from within Acrobat Pro:

1. Pages pane > all > Page Properties > Tab Order = Use Document Strcture
2. File > Properties > Advanced > Language
3. File > Properties > Initial View > Show Document Title
4. run the Accessibility > Full Check and amend any issues.