Let me know on Discord on what to add here if anything is a little confusing. Ill make sure to add onto this in the future

## Modal Functionality Overview

_Short Lore: It took me three attempts to get the Modal Functionality down. This is my attempt at making a modal using cards._

Anyways, my initial goal with the modal was to showcase every member with a short biography of themselves. 
Potential companies/recruiters can visit the website to access those active in FES easily and their roles and important links.

#### Modal Contains
- Name
- Role
- Biography 125 max word count (Desktop), 70 max words (Mobile)
- Linkedin Link
- Mail Link
- _Can add more icons and attach links to them_

### Modal Functionality
Inside **`team.html`** 
<br>
<br>
First there's 'Cards'. Essentially the mini preview of each member


<img width="325" alt="Screenshot 2024-06-18 at 12 58 08 AM" src="https://github.com/justsanchez/FESonline.github.io/assets/135465103/c996b6ed-2647-4320-abbf-d999bb0b0066">

The all-round **IMG**, and **ABOUT**, and now **Members Name** (S/O Jovani) text are wrapped around `<a>` tags that are used to call the modal popup for that specific 'Card'. _Meaning if the image or the about or the members name text is clicked, the modal opens_
<br>
This what calls the modal to display
```html
<a class="button" href="#memebersNamePOPUP">
</a>
```
#### Card Blueprint
```html
<div class="card" id="memebersNameCard">
    <a class="button open-modal" href="#memebersNamePOPUP">
    <img  src="images/imgHere.img" alt="**Fill this in with what the img is attempting to show**" loading="lazy">
    </a>
        <div class="card-info">
            <h6>Full Name Here</h6>
            <span>Role Here</span>
                <br>
            <div class="social-icon">
                <a class="button open-modal" href="#memebersNamePOPUP">
                <p>ABOUT</p>
                </a>
            </div>
        </div>
</div>
```

Modal Blue-print (what is shown to the user after clicking the card)

```HTML
<div id="memebersNamePOPUP" class="modaloverlay">
                <div class="modalstyles">
                    <img class="imgSizingonCard" src="images/imgHere.img" alt="**Fill this in with what the img is attempting to show**"
                        loading="lazy">
                    <a class="closemodal" href="#memebersNamePOPUP"></a>
                    <div class="modalcontent">
                        <div>
                            <h2 class="titleModal">Members Name</h2>
                            <p class="roleModal">Members Role</p>
                        </div>
                        <div class="showDesktop">
                            This will display on desktop (125 max word) 
                        </div>
                        <div class="showPhone">
                            This will display on mobile (max 70 words)
                        </div>
                        <div class="showDesktop">
                            This will the last fun facts on desktop if any 
                        </div>

                        <div class="logos borderForModal ">
                            <div class=" socialbtns">
                                <!--<li><a href="#" class="fa fa-lg fa-github"></a></li>-->
                                <a class="linkedinIconModal fa fa-lg fa-linkedin iconStyle"
                                    href="https://www.linkedin.com/in/memebersLinkedin"></a>
                                <a class="fa fa-lg fa-envelope iconStyle" href="mailto:memebersEmail"></a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

```

_now the fun part..._
<br>


#### Showcasing the Modal

When the page is first rendered, the modals not displayed because of `display: none;`

In `main.css`, _its in the main css incase of the use of more modals across the whole system_

```css
.modaloverlay {
  margin: 0;
  padding: 0;
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.7);
  z-index: 999;
}
```

Using the button class `class= "button`, I use JS to add event listeners, specifically 'click'.
So when the user clicks on a **specific** modal, it pulls its `href="memebersNamePOPUP"` to open up **their** modal by switching the `display: none;` to `display: block;`

In `script.js`
```javascript
// Get all modal links
const modalLinks = document.querySelectorAll('.button');

// Add click event listeners to modal links
modalLinks.forEach(link => {
  link.addEventListener('click', function (e) {
    e.preventDefault();
    const target = this.getAttribute('href').substring(1); // Remove the #
    const modal = document.getElementById(target);

    // Display the modal 
    modal.style.display = 'block';
    //  to prevent scrolling
    document.body.style.overflow = "hidden";


    // Close modal when clicking outside of it
    modal.addEventListener('click', function (e) {
      if (e.target === this) {
        this.style.display = 'none';
        // to enable scrolling
        document.body.style.overflow = "auto";

      }
    });

    // Close modal when clicking the close button
    const closeButton = modal.querySelector('.closemodal');
    closeButton.addEventListener('click', function (e) {
      e.preventDefault();
      modal.style.display = 'none';
      // to enable scrolling
      document.body.style.overflow = "auto";

    });
  });
});
```

## Updating Events

This is the template for the events  
```HTML
<div class="eventBox"  id = "uniqueEventID">
                <p class="date" 
                style="display: none;"
                >YEAR-MN-DN
                </p>
   
                <div class="eventImgBox">
                <img class="imgSizing" src="enterSourceHere/imageFromFolder" alt="Sample Img Here (always try to fill this out)">
                </div>
                <div class="infoBox">
                    <div class="eventTitle">
                        <p>Title Here</p>
                    </div>

                    <div class="eventInfo">
                        <p>
                            <i class="fa fa-calendar" aria-hidden="true"></i> Day, Mon DayNum (edit date here)
                             |
                             <i class="fa fa-clock-o" aria-hidden="true"></i> Hour Start - Hour End (edit time here)
                        </p>
                        <p>
                             <i class="fa fa-map-marker" aria-hidden="true"></i> Location (edit location here)
                        </p>
                    </div>
                    <div class="eventDesc">
                        <p>sajkndsakjdnas dnjkasnjkdjaksjd dasjdsajkdns dsajdnasndjk daskndsakjdjsa sjandasknjd!</p>
                    </div>

                </div>
</div>
```

### **Important Notes for updating events**
`uniqueEventID` is a unique identifier for each event div, A script runs every time the page is rendered and checks ```<p class="date" 
                style="display: none;"
                >YEAR-MN-DN
                </p>```. If the date within the `date` class is earlier than today, the script automatically hides the entire event div using the `uniqueEventID`, so the naming of the ID is crucial for this script to be successful. This eliminates the need for the developer to manually update the page for past events.




