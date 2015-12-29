To create new pages you'll need to add a template and a route in the `server.js` file

So if we wanted to add a contact page. 

- Create the file `contact.twig` in the `/views` directory

- If you so desire including the header and footer can be done with an include in twig http://twig.sensiolabs.org/doc/tags/include.html

```
{% include 'header.html' %}
    contact page content
{% include 'footer.html' %}
```

- create the route in express by adding an app.get to the server.js file.

```
app.get('/contact', function(req, res){
  res.render('contact.twig', {
   //pass variables to the template file per the below example.    
   //templateVar : "Hello World"
  });
});
```

once you've done this you can know navigate to the `/contact`