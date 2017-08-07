Welcome to the cuwip-nyc.github.io wiki!

# How to Edit this website

All the main pages can be found in the main folder of the repository. 

`index.html` for example is the home page

`about.md` is the about page.

On the top of each page is a section called the YAML front-matter. This contains meta information about the pages (i.e. like the page title)

After that comes the content. If the page is just text and maybe an image, then it can a markdown page `page.md` which uses basic formatting to style the page. If we need more complicated things, then the page is a standard html document. If you edit the content then push to repo, the jekyll software will automatically update everything. 

Don't edit anything in the `_site` folder. This is where the compiled site files live. Each page pulls the navigation and header files from the `include` folder. 

## Style/CSS

This page uses a Sass compiler to build CSS style sheets. If you want change colors of things the way to do it is most likely by editing the `_variables.scss` file. Then the css sheets will get rebuilt with that change. Don't edit the css files directly. 
