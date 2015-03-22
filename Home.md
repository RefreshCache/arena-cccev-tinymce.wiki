# Central TinyMCE HTML Editor[&para;](#Central-TinyMCE-HTML-Editor)

Central's implementation of TinyMCE was designed as a drop-in replacement for Arena's default Advanced HTML module that uses an old version of Telerik's RAD Editor. In an effort to speed up working on client-facing web content and simplifying the user interface, we decided to borrow from WordPress's implementation (We're pretty sure that WordPress nailed HTML editing).

# Installation[&para;](#Installation)

Installation is a piece of cake. Just copy the contents of the 'Core' folder in the SVN repository into your Arena installation under the following path: `Arena/UserControls/Custom/Cccev/Core`.

Now just define the module in Arena's modules admin page.

# Configuration[&para;](#Configuration)

There are currently 3 module settings.

1.  **Use MoxieCode File Manager**: It's defaulted to _true_, but make sure to set it to _false_ if you haven't purchased a license of [MoxieCode's File Manager plugin](http://tinymce.moxiecode.com/enterprise/mcfilemanager.php) for use on your server.
2.  **Enable Rich Text Editing**: We designed this HTML editor to be as stripped down as possible. That's why you have to opt-in to be able to use style selectors and font family/size selectors. If you want to enable this functionality, set it to _true_, otherwise we turn it off by default.
3.  **Style Selector CSS Path**: If you've enabled rich text editing, you can optionally pass in a custom stylesheet to include CSS style definitions specific to your website. _If you set this, make sure to provide a relative path (e.g. - `css/custom/cccev/style.css`). TinyMCE doesn't play well with absolute paths for the style selector._

# Tips[&para;](#Tips)

## Advanced Usage[&para;](#Advanced-Usage)

Keep in mind that TinyMCE is a "helpful" editor, in that it will **always** render valid HTML. This can be a challenge if you want to do some more advanced HTML hacking on your website and adding your own custom invalid HTML. Just be aware that TinyMCE will "fix" your "errors" if you try to use it this way.

The best workaround for this specific case is to craft your HTML manually in your editor of choice and paste it into the module definition in Arena's page admin area. The TinyMCE uses the same convention as Arena's editor does by storing the HTML content in the module details.

## Notes on MoxieCode's File Manager[&para;](#Notes-on-MoxieCodes-File-Manager)

If you're considering buying a license of the MoxieCode File Manager, there are a couple things to know:

MoxieCode advertises two products: Their File Manager and an Image Manager. You don't need both. The File Manager does everything the Image Manager does and more.

Installation is a piece of cake. Once you download the File Manager, just drop the "filemanager" folder under `UserControls/Custom/Cccev/Core/js/tinymce/plugins`, then flip the "Use MoxieCode File Manager" module setting to _true_.

The File Manager comes with a web.config file that you'll need to make a few tweaks to in order to get file uploads and insertions working properly.

*   **preview.wwwroot**: Enter the path to your Arena installation's web root (e.g. - `c:\Inetpub\wwwroot`).
*   **filesystem.path**: The directory that contains your Arena folder (e.g. - `c:\Inetpub\wwwroot`).
*   **filesystem.rootpath**: This will need to be a relative path to the folder where you want the images uploaded to (e.g. - `~/content/htmlimages/public`, the tilde + slash (`~/`) at the beginning is necessary).