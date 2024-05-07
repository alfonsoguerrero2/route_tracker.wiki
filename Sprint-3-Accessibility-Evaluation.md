After the completion of the third sprint, a final evaluation was carried out to ensure the website still meets the accessibility standards.

First, the proposed changes from the previous evaluation were revised to see if those were implemented successfully and if not, what the alternative solution was:

| Proposed change | Implemented? |
| --------------- | ------------ |
| Change 'Our Plans' to size h3 on Landing Page | Yes |
| Add a header on the Sign Up page as the text 'Already with us?' is size h2 | Changed the header size of 'Already with us?' to h1 instead |
| Label the sidebar | Added label 'Open Sidebar' |
| Add alternative text to the map on Add Post page | We have removed the map from the page altogether |
| Remove outer 'label' tag as it has been repeated twice on Add Post Page | Yes |
| Change the title on Add Post page to be a darker colour | Yes |
| Add label to the search input bar on Add Friends page | Yes |
| Add a label 'role="presentation"' to the layout table on Add Friends page | Yes |
| Change the  alternative text on the Logo to say "Logo which reads 'RouteTracker'" | Yes |


Since the last sprint, extra pages have been added and some have had significant changes, so a re-evaluation of these pages were also carried out. When looking at these pages, they were tested with the full functionality enabled. The outcome of the evaluation is detailed below:


## Main Website

### Home Page

| Attribute     | Comment       | Fix needed?  | How it will be resolved | Was it resolved? |
| ------------- | ------------- | ------------ | ----------------------- | ---------------- |
| Headers       | Skipped from h1 to h5  | No, there are no other headers present after the h5 size so it is not out of order and therefore still understood by a screen reader | N/A | N/A |
| Alternative Text  | All images have alternative text | No | N/A | N/A |
| Structure | Well-structured | No | N/A | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A| N/A |
| Contrast | Passed | No | N/A | N/A |
| ARIA  | N/A | N/A | N/A | N/A |


### Comments page

| Attribute     | Comment       | Fix needed?  | How it will be resolved | Was it resolved? |
| ------------- | ------------- | ------------ | ----------------------- | ---------------- |
| Headers       | Empty header above the map  | Yes | Remove the header tag and replace with a paragraph tag | Yes |
| Alternative Text  | Orphaned form label for the prompt text and no label on the "Post" button | Yes | Add a 'for' description to the label; the "Post" button however does not need a label as it is a submit button | Yes, added 'for="commentBody" to label |
| Structure | Well-structured | No | N/A | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A| N/A |
| Contrast | Passed | No | N/A | N/A |
| ARIA  | N/A | N/A | N/A | N/A |


### Friend Profile

| Attribute     | Comment       | Fix needed?  | How it will be resolved | Was it resolved? |
| ------------- | ------------- | ------------ | ----------------------- | ---------------- |
| Headers       | Skips from h1 to h5 | No, there are no headers after h5 so they are still in order and can be comprehended by a screen reader  | N/A | N/A |
| Alternative Text  | N/A  | N/A| N/A | N/A |
| Structure | Well-structured | No | N/A | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A| N/A |
| Contrast | Passed | No | N/A | N/A |
| ARIA  | N/A | N/A | N/A | N/A |


### My Posts

| Attribute     | Comment       | Fix needed?  | How it will be resolved | Was it resolved? |
| ------------- | ------------- | ------------ | ----------------------- | ---------------- |
| Headers       | Skipped from h1 to h5  | No - there are no other headers after h5 so screen readers will still be able to understand and communicate the content effectively | N/A | N/A |
| Alternative Text  | N/A | N/A| N/A | N/A |
| Structure | Well-structured | No | N/A | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A| N/A |
| Contrast | Passed | No | N/A | N/A |
| ARIA  | N/A | N/A | N/A | N/A |


### Shared Map

| Attribute     | Comment       | Fix needed?  | How it will be resolved | Was it resolved? |
| ------------- | ------------- | ------------ | ----------------------- | ---------------- |
| Headers       | Ordered  | No | N/A | N/A |
| Alternative Text  | N/A  | N/A| N/A | N/A |
| Structure | Well-structured | No | N/A | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A| N/A |
| Contrast | Passed | No | N/A | N/A |
| ARIA  | N/A | N/A | N/A | N/A |


## Admin

### Admin main view

| Attribute     | Comment       | Fix needed?  | How it will be resolved | Was it resolved? |
| ------------- | ------------- | ------------ | ----------------------- | ---------------- |
| Headers       | In order  | No  | N/A | N/A |
| Alternative Text  | Need to add a label to the sidebar toggle | Yes | Add label "Open Sidebar" | Yes |
| Structure | Well-structured | No | N/A | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A| N/A |
| Contrast | Passed | No | N/A | N/A |
| ARIA  | N/A | N/A | N/A | N/A |

### View Users

| Attribute     | Comment       | Fix needed?  | How it will be resolved | Was it resolved? |
| ------------- | ------------- | ------------ | ----------------------- | ---------------- |
| Headers       | In order  | No  | N/A | N/A |
| Alternative Text  | The search bar and filter selection menu need to have a label  | Yes | Add aria-labels of "searchInput" and "filterSearch" | Yes |
| Structure | Well-structured | No | N/A | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A | N/A |
| Contrast | Passed | No | N/A | N/A |
| ARIA  | Need labels for search and filter | Yes | Add aria-labels | Yes |

### View Posts

| Attribute     | Comment       | Fix needed?  | How it will be resolved | Was it resolved? |
| ------------- | ------------- | ------------ | ----------------------- | ---------------- |
| Headers       | In order | No  | N/A | N/A |
| Alternative Text  | The search bar and filter selection menu need to have a label  | Yes | Add aria-labels of "searchInput" and "filterSearch" | Yes |
| Structure | Well-structured | No | N/A | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A | N/A |
| Contrast | Passed | No | N/A | N/A|
| ARIA  | Need labels for search and filter | Yes | Add aria-labels | Yes |


## Moderator

### Moderator view

| Attribute     | Comment       | Fix needed?  | How it will be resolved | Was it resolved? |
| ------------- | ------------- | ------------ | ----------------------- | ---------------- |
| Headers       | In order | No  | N/A | N/A |
| Alternative Text  | The search bar and filter selection menu need to have a label  | Yes | Add aria-labels of "search" and "filter" | Yes |
| Structure | Well-structured | No | N/A | N/A |
| Screen Reader Accessibility | N/A | N/A | N/A | N/A |
| Contrast | Passed | No | N/A | N/A |
| ARIA  | Need labels for search and filter | Yes | Add aria-labels | Yes |



Any pages which were not covered again had the same outcome as the previous sprint evaluation or the issues have been resolved in the revision of actions above.

