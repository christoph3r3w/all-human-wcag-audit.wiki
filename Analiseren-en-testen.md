****I tested the website of the government of Curaçao to see how accessible it is. here are my results.****

## Lighthouse test results
The website scored 74 points for accessibility
* The headings were not in proper sequential order 
* The foreground and background colors did not have good contrast to differentiate them 
  from each other. 
  > You can correct this by making sure your color pallet has proper contrast since the 
  beginning. 

  > You can also use the dev tool in the browser to check the contrast ratio.
* Some of the images and iframes don’t have an alt name or title that can be read by screen readers

![Screenshot 2023-10-16 115829](https://github.com/christoph3r3w/all-human-wcag-audit/assets/144007933/b2b442b0-b5c7-4886-89fc-ad1c4b3f8d07)
![Screenshot 2023-10-16 120237](https://github.com/christoph3r3w/all-human-wcag-audit/assets/144007933/e0683a5b-f022-49e8-b67d-6046059d1ed1)
![Screenshot 2023-10-16 120133](https://github.com/christoph3r3w/all-human-wcag-audit/assets/144007933/1ae0744c-3d3e-4370-acff-ed04913af883)

## Handmatig and Interactive elements test results  
I did this test according to the A11y checklist, and I had the following results.

**Can be fixed**🛠️
* There is no visual cue around selected objects when navigating with the tab key.
> This can be fixed by giving every element with a tabindex a border that makes it more apparent.
* Some ARIA labels are missing.
* some of the links in the navigation bar become light-yellow during hover or active state when the website is in mobile mode. Which is not good for visibility since the background is white.

![Screenshot 2023-10-17 193557](https://github.com/christoph3r3w/all-human-wcag-audit/assets/144007933/00292fff-bb5d-46e7-a339-b57ed7d2645c)
![Screenshot 2023-10-17 193635](https://github.com/christoph3r3w/all-human-wcag-audit/assets/144007933/20f59561-b502-497f-a6cc-2f9f2d513a70)
![Screenshot 2023-10-17 193645](https://github.com/christoph3r3w/all-human-wcag-audit/assets/144007933/820208c9-c79c-4d81-a330-dbee5ac24bbb)

**What was good**👍
* every page has a unique title
* They made sure that animations are subtle and do not flash too much.

## Screenreader test
I used NVDA for this test and these are the results:

* The tabindex gets overwritten by animations. Every time an animation occurs the focus goes from the current selected section to the animated section.
* Every element was selectable. Which is good.

## Headings and landmark test 
* The website had a decent heading hierarchy.
* Some of the elements don't have an assigned role.

![Screenshot 2023-10-17 212828](https://github.com/christoph3r3w/all-human-wcag-audit/assets/144007933/f93e0016-3864-4dcc-bd0d-73cca2b25764)
> This is the accessibility tree for a link that goes to the _news_ page

