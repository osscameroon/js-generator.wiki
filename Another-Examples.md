Given these HTML, these are JS we get respectively:

# Example 1

```html

<!-- Button trigger modal -->
<button type="button" class="btn btn-primary" data-toggle="modal" data-target="#exampleModal">
  Launch demo modal
</button>

<!-- Modal -->
<div class="modal fade" id="exampleModal" tabindex="-1" role="dialog" aria-labelledby="exampleModalLabel" aria-hidden="true">
  <div class="modal-dialog" role="document">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title" id="exampleModalLabel">Modal title</h5>
        <button type="button" class="close" data-dismiss="modal" aria-label="Close">
          <span aria-hidden="true">&times;</span>
        </button>
      </div>
      <div class="modal-body">
        ...
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-dismiss="modal">Close</button>
        <button type="button" class="btn btn-primary">Save changes</button>
      </div>
    </div>
  </div>
</div>
```

```javascript

let button = document.createElement("button");
button.setAttribute("type", "button");
button.setAttribute("class", "btn btn-primary");
button.setAttribute("data-toggle", "modal");
button.setAttribute("data-target", "#exampleModal");
button.appendChild(document.createTextNode("Launch demo modal "));

let h5 = document.createElement("h5");
h5.setAttribute("class", "modal-title");
h5.setAttribute("id", "exampleModalLabel");
h5.appendChild(document.createTextNode("Modal title "));

let span = document.createElement("span");
span.setAttribute("aria-hidden", "true");
span.appendChild(document.createTextNode("× "));

let button_ = document.createElement("button");
button_.setAttribute("type", "button");
button_.setAttribute("class", "close");
button_.setAttribute("data-dismiss", "modal");
button_.setAttribute("aria-label", "Close");
button_.appendChild(span);

let div = document.createElement("div");
div.setAttribute("class", "modal-header");
div.appendChild(h5);
div.appendChild(button_);

let div_ = document.createElement("div");
div_.setAttribute("class", "modal-body");
div_.appendChild(document.createTextNode("... "));

let button__ = document.createElement("button");
button__.setAttribute("type", "button");
button__.setAttribute("class", "btn btn-secondary");
button__.setAttribute("data-dismiss", "modal");
button__.appendChild(document.createTextNode("Close "));

let button___ = document.createElement("button");
button___.setAttribute("type", "button");
button___.setAttribute("class", "btn btn-primary");
button___.appendChild(document.createTextNode("Save changes "));

let div__ = document.createElement("div");
div__.setAttribute("class", "modal-footer");
div__.appendChild(button__);
div__.appendChild(button___);

let div___ = document.createElement("div");
div___.setAttribute("class", "modal-content");
div___.appendChild(div);
div___.appendChild(div_);
div___.appendChild(div__);

let div____ = document.createElement("div");
div____.setAttribute("class", "modal-dialog");
div____.setAttribute("role", "document");
div____.appendChild(div___);

let div_____ = document.createElement("div");
div_____.setAttribute("class", "modal fade");
div_____.setAttribute("id", "exampleModal");
div_____.setAttribute("tabindex", "-1");
div_____.setAttribute("role", "dialog");
div_____.setAttribute("aria-labelledby", "exampleModalLabel");
div_____.setAttribute("aria-hidden", "true");
div_____.appendChild(div____);


```

# Example 2

```html

 <div>
  
    <h1>Open Source Society Cameroon</h1>
    
    <p>jsgenerator : Translating from Html to Js</p>
    
    <h2>About</h2>
    
    <p>
      
          The goal is to generate Javascript from HTML following the JavaScript DOM structure. 
          Sometimes, we forget how to use javascript to build dynamic web apps. 
          Thus, the goal of this project is helping developers gaining time by producing javascript code as output based on html as input. 
          This project will be very useful for beginners learning html and javascript.

    </p>
      
    <p>
      
          The project is based on <a href="https://jsoup.org/">jsoup library, a java html parser</a> / <a href="https://github.com/jhy/jsoup/">Jsoup GitHub Repository</a> .It's all about using nodes to generate javascript.
      
    </p>
      
    <p>
      
          Actually, it's just a console program but gradually we will build a Maven/Gradle library then a web app translating from Html to Js, an app similar to  <a href="https://translate.google.com/">Google Translate</a>.

    </p>
      
</div>

```

```javascript

let h1 = document.createElement("h1");
h1.appendChild(document.createTextNode("Open Source Society Cameroon "));

let p = document.createElement("p");
p.appendChild(document.createTextNode("jsgenerator : Translating from Html to Js "));

let h2 = document.createElement("h2");
h2.appendChild(document.createTextNode("About "));

let p_ = document.createElement("p");
p_.appendChild(document.createTextNode("The goal is to generate Javascript from HTML following the JavaScript DOM structure. 
          Sometimes, we forget how to use javascript to build dynamic web apps. 
          Thus, the goal of this project is helping developers gaining time by producing javascript code as output based on html as input. 
          This project will be very useful for beginners learning html and javascript. "));

let a = document.createElement("a");
a.setAttribute("href", "https://jsoup.org/");
a.appendChild(document.createTextNode("jsoup library, a java html parser "));

let a_ = document.createElement("a");
a_.setAttribute("href", "https://github.com/jhy/jsoup/");
a_.appendChild(document.createTextNode("Jsoup GitHub Repository "));

let p__ = document.createElement("p");
p__.appendChild(document.createTextNode("The project is based on "));
p__.appendChild(a);
p__.appendChild(document.createTextNode("/ "));
p__.appendChild(a_);
p__.appendChild(document.createTextNode(".It's all about using nodes to generate javascript. "));

let a__ = document.createElement("a");
a__.setAttribute("href", "https://translate.google.com/");
a__.appendChild(document.createTextNode("Google Translate "));

let p___ = document.createElement("p");
p___.appendChild(document.createTextNode("Actually, it's just a console program but gradually we will build a Maven/Gradle library then a web app translating from Html to Js, an app similar to "));
p___.appendChild(a__);
p___.appendChild(document.createTextNode(". "));

let div = document.createElement("div");
div.appendChild(h1);
div.appendChild(p);
div.appendChild(h2);
div.appendChild(p_);
div.appendChild(p__);
div.appendChild(p___);


```

