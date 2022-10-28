### Description

We can generate PDF file of our documents and download it in order to save it for later use. So, we have implemented this feature using **Rotativa** package. 
**Rotativa** is an **open-source package**. We can easily generate the pdf using the Rotativa library. It uses the _wkhtmltopdf_ tool which is used to create a PDF document from HTML that renders in the browser.


The Rotativa framework provides Rotativa namespace. This namespace contains the following classes:
1. **ActionAsPdf** – accepts a View named as string parameter so that it can be converted into PDF.
2. **PartialViewAsPdf** – returns partial view as PDF.
3. **UrlAsPdf** – enables to return any URL as PDF.
4. **ViewAsPdf** – returns the result as PDF instead of HTML Response.


### NuGet Packages
We need to install **Rotativa.AspNetCore** packages from NuGet Package Manager.

Next, we need to add a new Folder in WWW with the name **Rotativa** and inside this folder, we are going to add **wkhtmltopdf.exe** and **wkhtmltoimage.exe** files.

### What is wkhtmltopdf (wkhtmltopdf.exe)?

_wkhtmltopdf_ is a C library.

_wkhtmltopdf_ and _wkhtmltoimage_ are open source (LGPLv3) command line tools to render HTML into PDF and various image formats using the Qt Web Kit rendering engine.


We have used **ViewAsPdf** class and generated the PDF for the document like below;

` public class GeneratePDFController : Controller`
    `{`
        `public async Task<IActionResult> Index()`
        `{`
            `return View(Invoice.GetOne());`
        `}`

        `public IActionResult GeneratePdf()`
        `{`
            `return new ViewAsPdf(Invoice.GetOne());`
        `}`
    `}`

![GeneratePdf](https://user-images.githubusercontent.com/80381121/198296827-d6b36e10-d04b-404d-b071-f7cdf349953f.png)

