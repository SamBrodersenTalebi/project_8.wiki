# OpenClassrooms To-do List Audit
### Performance 
The metrics of the To-do app covers the loading process of the site.
![image](https://user-images.githubusercontent.com/44803892/72593503-6e843800-3905-11ea-8698-354f373ce740.png)
It takes 2.0 s before the page is fully interactive. Furthermore the speed index is set at 2.0 s indicating that contents of the page takes 2 seconds to be visibly populated.

**Opportunities**:

This section outlines how to improve performance.
![image](https://user-images.githubusercontent.com/44803892/72594050-d6874e00-3906-11ea-9b33-bc1448636641.png)
* Minify the js files, you can save up to 0.15 seconds. The minification can be done using Terser which is a compression tool.
* Eliminate render-blocking resources. The base.css and index.css are both blocking the first paint of the page. 


### Accessibilty 
* can be improved by writing alt text for objects and images 
* `<li>` elements should be contained within `<ol>` or `<ul>`.

### Best practices
* Errors logged to the console "Failed to load resource: the server responded with a status of 404" URL: /learn.json

### SEO
* Missing `<meta name=description>` --> decreases search traffic
* Does not use legible font sizes. The font size in the footer is < 12px

# Comparision TodoListMe 
### Performance
The TodoListMe page scores a much lower perfomance score of 48 compared to the other app. The problems are outlined in the metrics:
![image](https://user-images.githubusercontent.com/44803892/72596793-c1152280-390c-11ea-8078-66ab1e7f6a4c.png)
* It takes 11.0 s for the page to become fully interactive compared to 2 s for the other to-do page.
* 10.2 s before the page is minimally interactive compared to 2 s.
* 480 ms of the longest task compared to 20 ms. This is 24 times slower.

**Opportunities:**
![image](https://user-images.githubusercontent.com/44803892/72597261-a8593c80-390d-11ea-8401-1b33b3f80046.png)
Improve performance by minfiying JavaScript (one thing that is common among both pages), change image format to JPEG etc.

**Diagnostics:** 
![image](https://user-images.githubusercontent.com/44803892/72597821-d723e280-390e-11ea-81bb-56d6f03fbb60.png)
Both pages should reduce the length of the chains. You can reduce it by downloading all critical assets as early as possible.

### Accessibility
* Improve contrast between foreground- and background color. The contrasts on the other page is greater --> easier for users to read the text. 
* Both pages need to provide images with alt attributes
* This page does not give unique id's --> may cause the first element to only be accessible. 

### Best Practices
* This site doesn't use HTTPS. Good practise to handle sensitive data.
* Both sites should use HTTP/2 (Revision of the HTTP network protocol. HTTP/2 will make our applications faster, simpler, and more robust)

### SEO 
* No `<meta name="viewport">` found
* Both sites should use legible font sizes

Frame opportunities. Testing on local server (limitation of testing), it going to affect performance as it is not on remote server. Another limitation is that if the site contains add then it can affect the performance as well. Ad blocker also have an effect on the performance of the site.