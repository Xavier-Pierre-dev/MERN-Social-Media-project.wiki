<div class="codepen" data-height="265" data-theme-id="dark" data-default-tab="html,result" data-user="xavier-pierre-dev" data-slug-hash="mdWWoPY" data-prefill='{"title":"Freecodecamp : Portfolio","tags":[],"scripts":[],"stylesheets":[]}'>
  <pre data-lang="html">&lt;script src="https://cdn.freecodecamp.org/testable-projects-fcc/v1/bundle.js">&lt;/script>

&lt;header>
&lt;nav id="navbar">
  &lt;ul>
    &lt;li>&lt;a class="nav-link" href="#welcome-section" >About&lt;/a>&lt;/li>
    &lt;li>&lt;a class="nav-link" href="#projects" >Work&lt;/a>&lt;/li>
    &lt;li>&lt;a class="nav-link" href="#contact" >Contact&lt;/a>&lt;/li>
  &lt;/ul>
&lt;/nav>
&lt;/header>

&lt;main>
  &lt;section id="welcome-section">
    &lt;h1>&lt; Portfolio />&lt;/h1>
  &lt;/section>
  
  &lt;section id="projects">
    &lt;h2>These are some of my project :&lt;/h2>
    
    &lt;div class="project-galerie">
    &lt;article class="project-tile">
      &lt;a href="https://codepen.io/xavier-pierre-dev/pen/GRWWxeZ" target="_blank">
        &lt;img class="project-image" src="https://bibliomnivoressite.files.wordpress.com/2017/10/code-1076536_960_720.jpg" alt="project">&lt;/img>        
        &lt;h3>Project 1&lt;/h3>
      &lt;/a>
    &lt;/article>
  
      &lt;article class="project-tile">
      &lt;a href="https://codepen.io/xavier-pierre-dev/pen/GRWWxeZ" target="_blank">
        &lt;img class="project-image" src="https://bibliomnivoressite.files.wordpress.com/2017/10/code-1076536_960_720.jpg" alt="project">&lt;/img>        
        &lt;h3>Project 2&lt;/h3>
      &lt;/a>
    &lt;/article>

    &lt;article class="project-tile">
      &lt;a href="https://codepen.io/xavier-pierre-dev/pen/GRWWxeZ" target="_blank">
        &lt;img class="project-image" src="https://bibliomnivoressite.files.wordpress.com/2017/10/code-1076536_960_720.jpg" alt="project">&lt;/img>        
        &lt;h3>Project 3&lt;/h3>
      &lt;/a>
    &lt;/article>

    &lt;article class="project-tile">
      &lt;a href="https://codepen.io/xavier-pierre-dev/pen/GRWWxeZ" target="_blank">
        &lt;img class="project-image" src="https://bibliomnivoressite.files.wordpress.com/2017/10/code-1076536_960_720.jpg" alt="project">&lt;/img>        
        &lt;h3>Project 4&lt;/h3>
      &lt;/a>
    &lt;/article>

    &lt;article class="project-tile">
      &lt;a href="https://codepen.io/xavier-pierre-dev/pen/GRWWxeZ" target="_blank">
        &lt;img class="project-image" src="https://bibliomnivoressite.files.wordpress.com/2017/10/code-1076536_960_720.jpg" alt="project">&lt;/img>        
        &lt;h3>Project 5&lt;/h3>
      &lt;/a>
    &lt;/article>

    &lt;article class="project-tile">
      &lt;a href="https://codepen.io/xavier-pierre-dev/pen/GRWWxeZ" target="_blank">
        &lt;img class="project-image" src="https://bibliomnivoressite.files.wordpress.com/2017/10/code-1076536_960_720.jpg" alt="project">&lt;/img>        
        &lt;h3>Project 6&lt;/h3>
      &lt;/a>
    &lt;/article>
    &lt;article class="project-tile">
      &lt;a href="https://codepen.io/xavier-pierre-dev/pen/GRWWxeZ" target="_blank">
        &lt;img class="project-image" src="https://bibliomnivoressite.files.wordpress.com/2017/10/code-1076536_960_720.jpg" alt="project">&lt;/img>        
        &lt;h3>Project 7&lt;/h3>
      &lt;/a>
    &lt;/article>

    &lt;article class="project-tile">
      &lt;a href="https://codepen.io/xavier-pierre-dev/pen/GRWWxeZ" target="_blank">
        &lt;img class="project-image" src="https://bibliomnivoressite.files.wordpress.com/2017/10/code-1076536_960_720.jpg" alt="project">&lt;/img>        
        &lt;h3>Project 8&lt;/h3>
      &lt;/a>
    &lt;/article>
&lt;/div>

  &lt;/section>
  
  &lt;section id="contact">
    &lt;h2>Contact&lt;/h2>
    &lt;a href="https://github.com/Xavier-Pierre-dev" id="profile-link" target="_blank">Github&lt;/a>
  &lt;/section>
  
  
&lt;/main>

&lt;footer>
  &lt;p>This project is a freeCodeCamp project. So it's just a fake portfolio. &lt;/p>
&lt;/footer></pre>
  <pre data-lang="css">:root{
  --bg-color-greyblack: #28282B;
  --bg-color-white: #f3f3f3;
  --nbr-column-project-max:4;
  
}

* {
  margin:0;
  padding:0;
}

header {
  display:flex;  
  width:100%;
  padding: 5px 0px 5px 0px;
  align-items:center;
  justify-content:flex-end;
  border: 1px solid lightgrey;
  background-color: var(--bg-color-white);
  position:fixed;
  height:45px;
  box-shadow:0px 10px 5px rgba(0,0,0,0.3);
}

nav {
  padding:0px 30px 0px 30px;
  
}

nav ul{
  display:flex;
}

nav li {
  list-style:none;
  margin:30px;
}

nav  a {
  text-decoration:none;
  color: black;

}

#welcome-section {
  display:flex;
  align-items:center;
  justify-content:center;
  height:100vh;
  background-color:var(--bg-color-greyblack);
}

#welcome-section h1 {
  color:white;
  font-size:40px;
}



#projects {
  padding:100px 30px 0px 30px;
  background-color:var(--bg-color-white);
}

h2 {
  text-align:center;
}


#contact {
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  height:100vh;
  background-color:var(--bg-color-greyblack);
}

#contact h2 {
  color:white;
  font-size:40px;
}

#contact a {
  text-decoration:none;
  color:white;
}



footer {
  background:black;
  color:white;
  padding:20px;
  
}
footer p {
  text-align:right;
}
footer a {
  text-decoration:none;
  Color:red;
  font-weight:900;
}

.project-galerie{
  display:flex;
  flex-wrap:wrap;
  width:80%;
  /* image width of the image / 4 (multiple of 2) * (--nbr-column-project-max) and the + 100 is here for have some margin beetween element */
  max-width:calc(calc((960px / 4)) * var(--nbr-column-project-max) + 100px);
  margin: 30px auto;
  justify-content:center;
  
}

.project-tile {
  width: calc(960px / 4);
  margin:10px;
  overflow:hidden;
  flex-shrink: 0;
  background-color:#28282B;
  border-radius:5px;
  box-shadow:10px 10px 5px rgba(0,0,0,0.3);
}

.project-tile:hover {
  transform: scale(1.1);
  transition: transform .2s;
}

.project-image {
  width:100%;
  height: calc(540px / 4);
}

.project-tile a {
  display:flex;
  flex-direction:column;
  text-decoration: none;   
}

.project-tile h3{
  color:#f3f3f3;
  align-items:center;
  text-align:center;
  margin:auto;
  padding:10px;
}


@media (max-width: 750px){
  header {
    justify-content:center;
  }

}</pre>
  <pre data-lang="babel">// !! IMPORTANT README:

// You may add additional external JS and CSS as needed to complete the project, however the current external resource MUST remain in place for the tests to work. BABEL must also be left in place. 

/***********
INSTRUCTIONS:
  - Select the project you would 
    like to complete from the dropdown 
    menu.
  - Click the "RUN TESTS" button to
    run the tests against the blank 
    pen.
  - Click the "TESTS" button to see 
    the individual test cases. 
    (should all be failing at first)
  - Start coding! As you fulfill each
    test case, you will see them go   
    from red to green.
  - As you start to build out your 
    project, when tests are failing, 
    you should get helpful errors 
    along the way!
    ************/

// PLEASE NOTE: Adding global style rules using the * selector, or by adding rules to body {..} or html {..}, or to all elements within body or html, i.e. h1 {..}, has the potential to pollute the test suite's CSS. Try adding: * { color: red }, for a quick example!

// Once you have read the above messages, you can delete all comments. 
</pre></div>
<script async src="https://cpwebassets.codepen.io/assets/embed/ei.js"></script>