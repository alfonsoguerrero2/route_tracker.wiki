After the completion of the third sprint, we carried out a final evaluation to ensure the website is still accessible.

First, we revised the proposed changes from the previous evaluation to see if those were implemented successfully

| Proposed change | Implemented? |
| --------------- | ------------ |
| Change 'Our Plans' to size h3 on Landing Page | Yes |
| Add a header on the Sign Up page as the text 'Already with us?' is size h2 | Changed the header size of 'Already with us?' to h1 instead |
| Label the sidebar | Added label 'sidebar-toggle' |
| Add alt text to the maps | - |
| Remove outer 'label' tag as it has been repeated twice on Add Post Page | - |
| Change the title on Add Post page to be a darker colour | Yes |
| Add label to the search input bar on Add Friends page | Yes |

### Landing Page

| Attribute     | Comment       | Fix needed?  | How it will be resolved|
| ------------- | ------------- | ------------ | ---------------------- |
| Headers       | The 'h3' header size is skipped | Yes      | Change 'Our Plans' to size h3 |
| Alternative Text  | All images have relevant and informative alternative text | No | N/A  |
| Structure | Well-ordered  | No | N/A |
| Screen Reader Accessibility | All elements labelled | No | N/A |
| Contrast | Passed - Acceptable ratio  | No      | N/A  |
| ARIA  | N/A  | N/A | N/A |


### Sign Up

| Attribute     | Comment       | Fix needed?  | How it will be resolved|
| ------------- | ------------- | ------------ | ---------------------- |
| Headers       | Missing 'h1' header size  | Yes | Add a heading on the page which says 'Sign Up'|
| Alternative Text  | N/A - No images on this page  | N/A | N/A |
| Structure | Well-structured  | No      | N/A  |
| Screen Reader Accessibility | Well-labelled form input boxes and buttons | No | N/A |
| Contrast | Passed - Acceptable ratio  | No | N/A  |
| ARIA  | N/A  | N/A | N/A |

### Log In

| Attribute     | Comment       | Fix needed?  | How it will be resolved|
| ------------- | ------------- | ------------ | ---------------------- |
| Headers       | Missing 'h1' size  | No - The space where a text header would be is filled with our logo instead | N/A |
| Alternative Text  | Suspicious alternative text on the logo | No - The text currently says 'logo' which is descriptive enough | N/A |
| Structure | Well-structured  | No      | N/A  |
| Screen Reader Accessibility | Well-labelled form input boxes and buttons | No | N/A |
| Contrast | Passed - Acceptable ratio  | No | N/A  |
| ARIA  | Good use of autocomplete to make it easier for the user to enter their information | No | N/A |

### Add Membership

| Attribute     | Comment       | Fix needed?  | How it will be resolved|
| ------------- | ------------- | ------------ | ---------------------- |
| Headers       | Header size 'h2' is skipped | No - There is no second heading | N/A |
| Alternative Text  | N/A  | N/A       | N/A  |
| Structure | Good use of structural elements to separate content | No | N/A |
| Screen Reader Accessibility | The iframe needs a title  | Yes | Add a title to the sidebar itself and each element on it |
| Contrast | Passed - Acceptable ratio  | No | N/A  |
| ARIA  | Iframe not labelled  | Yes | Add titles to sidebar elements  |

### Home Page

| Attribute     | Comment       | Fix needed?  | How it will be resolved|
| ------------- | ------------- | ------------ | ---------------------- |
| Headers       | Skipped headers 'h2' to 'h4'  | No - There is only one main heading on the page, the 'h5' sized text is for a smaller element so the text size needs to correspond so it fits in the frame      | N/A |
| Alternative Text  | Nearby images have the same alternative text (Markers on the map)  | No?* - (not sure what the markers currently label, start and end?) | N/A |
| Structure | Well-structured  | No | N/A  |
| Screen Reader Accessibility | Well-labelled form input boxes | No | N/A |
| Contrast | Passed | No | N/A |
| ARIA  | Tabindex value of 0 present | No, the tabindex should only be above 0 if the user should be able to navigate to the element by keyboard, but this is not necessary for the point on the map this refers to | N/A |

### Add Post

| Attribute     | Comment       | Fix needed?  | How it will be resolved|
| ------------- | ------------- | ------------ | ---------------------- |
| Headers       | In order  | No      | N/A |
| Alternative Text  | Null or empty alternative text when the map is created | ? not sure (should the map have a title/label?) | N/A |
| Structure | Well-structured  | No | N/A |
| Screen Reader Accessibility | Orphaned form label 'Select a GPX File:' | Yes | Remove outer 'label' tag as this has been repeated twice |
| Contrast | Very low contrast between text and background colours for the header ‘Add a New Post’ | Yes | Make the text colour darker; a dark grey or black would be best |
| ARIA  | N/A  | N/A | N/A |

### Add Friends

| Attribute     | Comment       | Fix needed?  | How it will be resolved|
| ------------- | ------------- | ------------ | ---------------------- |
| Headers       | In order  | N/A | N/A |
| Alternative Text  | N/A  | N/A | N/A |
| Structure | Well-structured | No | N/A |
| Screen Reader Accessibility | Missing form label for search input bar. Layout Table used which can be difficult for screen readers to interpret without signage | Yes | Add a label to the search input. Add a 'th' header to the layout table |
| Contrast | Passed | No | N/A |
| ARIA  | N/A | N/A | N/A |

### Profile 

| Attribute     | Comment       | Fix needed?  | How it will be resolved|
| ------------- | ------------- | ------------ | ---------------------- |
| Headers       | Skipped 'h1'   | No - There is no main header on this page | N/A |
| Alternative Text  | N/A | N/A | N/A |
| Structure | Well-structured | No | N/A |
| Screen Reader Accessibility | All buttons informatively labelled | No | N/A |
| Contrast | Passed | No | N/A |
| ARIA  | N/A | N/A | N/A |

### Shared Map

| Attribute     | Comment       | Fix needed?  | How it will be resolved|
| ------------- | ------------- | ------------ | ---------------------- |
| Headers       | In order  | No  | N/A |
| Alternative Text  | N/A  | N/A| N/A |
| Structure | Well-structured | No | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A|
| Contrast | N/A | N/A| N/A |
| ARIA  | N/A | N/A | N/A |