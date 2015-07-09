Often times websites contain content that is not purely HTML or CSS. Sometimes events or digital documents must be redistributed on a website in Adobe PDF, Microsoft Word or other proprietary format. In these cases while the content is not HTML based an effort can still be made to create content that is Accessible.

## Creating Accessible Documents from a Word Processor Application

When using a Word Processor application such as Libre Office or Microsoft Word, we recommend that the content author attempt to make use of [Styles or Headings within your documents](http://www.wikihow.com/Use-Styles-in-Word-Processing).

While a Word Processor may seem like a simple tool serious study must be undertaken to fully learn it's appropriate use. For example, often times content authors will bold text to be seen as headings or use tables as a means to create fake visual columns within content &mdash; these are workflows that are to be avoided as they lead to inaccessible documents. A proper walkthrough of document creation is beyond the scope of this document but there are numerous examples available online. For example this [slideshow presentation](http://2011.rmll.info/IMG/odp/CreatingAccessibleDocuments_CStrobbe_RMLL_20110713.odp) by the [AEGIS Project - Open Accessibility Everywhere](http://www.aegis-project.eu/) group.

## Creating a PDF from a digital document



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

