# Introduction

Accessibility in Web development means enabling as many people as possible to use Web sites, even when those people's abilities are limited in some way. Here we provide information on developing content to be accessible.

"The Web is fundamentally designed to work for all people, whatever their hardware, software, language, culture, location, or physical or mental ability. When the Web meets this goal, it is accessible to people with a diverse range of hearing, movement, sight, and cognitive ability." 

## How to improve accessibility in web forms

### Labels

This approach to providing form labels is fine for people with good sight who can identify the relationship between form label and form field spatially. 

## Example of accessible code

```html
<label for="first_name">Your First Name</label>
<input id="first_name" type="text" name="fname"/>
```

When forms and labels are bound to one another using this method, screen readers automatically announce label text when focus is moved to the corresponding form field. This is equivalent to a sighted person glancing at the label text as they move to the form field in question. It is easy to see how the majority of visually impaired users would prefer this to being forced into performing monotonous navigational actions in order to identify the purpose of every form field provided. Ensuring form labels and fields are explicitly bound to one another also has another benefit: if a correctly bound form label is clicked the cursor will be moved to the bound form field automatically.

This functionality is useful for people who have motor impairment diseases or poor hand to eye co-ordination. This effectively ensures that the form label acts as an extended hit area for the form field creating a better all round user experience.

### Fieldsets

Fieldset tags are used as a mechanism for grouping related sections of forms.  Correctly implemented `<fieldset> `tags have benefits for various people.  By default `<fieldset>` tags provide a visual outline around the form field grouping.  This can be extremely beneficial for people with cognitive disabilities as it effectively breaks the form into smaller subsections, making the form easier to interpret in the first instance.

Assistive technologies such as screen readers provide varying degrees of functional support for `<fieldset>` and `<legend>` tags. While some will ignore the groupings, providing no extra benefit, other screen readers will identify a fields form grouping when it gains focus, announcing the text within the corresponding` <legend> `tag before the fields label.

### Legends

The `<legend>` tag should be used to provide descriptions of the form groupings on the page. For any given `<fieldset>` there should always be one associated `<legend>` tag. This should appear directly after the opening `<fieldset>` tag and should provide a descriptive context from which the purpose of following form fields can be identified. If legend tags are not implemented effectively, people with cognitive disabilities may find it hard to identify the context of the form, and hence the purpose of the form fields that follow are more likely to be ambiguous.

### Using Fieldsets and legends

```html
<form action="some-script.php">
  <fieldset>
    <legend>Broadband Payment Form</legend>
      <fieldset>
        <legend>Your broadband account</legend>
        <label for="fName">First Name</label>
        <input id="fName" type="text" name="fName"/>
        <label for="sName">Surname</label>
        <input id="sName" type="text" name="sName"/>
        <label for="aNum">Account Number</label>
        <input id="aNum" type="text" name="aNum"/>
      </fieldset>
 
      <fieldset>
        <legend>Your banking details</legend>
        <label for="aNum2">Account Number</label>
        <input id="aNum2" type="text" name="aNum"/>
        <label for="eDate">Expiry Date</label>
        <input id="eDate" type="text" name="eDate"/>
      </fieldset>
   </fieldset>
</form>
```

## Examples of accessible form controls 

### Textareas

```html
<label for="name">Name:</label>
<input id="name" type="text" name="textfield">
```

### Checkboxes 

```html
<fieldset>
<legend>Select your pizza toppings:</legend>
<input id="ham" type="checkbox" name="toppings" value="ham">
<label for="ham">Ham</label><br>
<input id="pepperoni" type="checkbox" name="toppings" value="pepperoni">
<label for="pepperoni">Pepperoni</label><br>
<input id="mushrooms" type="checkbox" name="toppings" value="mushrooms">
<label for="mushrooms">Mushrooms</label><br>
<input id="olives" type="checkbox" name="toppings" value="olives">
<label for="olives">Olives</label>
</fieldset>
```

### Radio buttons

```html
<fieldset>
<legend>Choose a shipping method:</legend>
<input id="overnight" type="radio" name="shipping" value="overnight">
<label for="overnight">Overnight</label><br>
<input id="twoday" type="radio" name="shipping" value="twoday">
<label for="twoday">Two day</label><br>
<input id="ground" type="radio" name="shipping" value="ground">
<label for="ground">Ground</label>
</fieldset>
```

### Select menus

```html
<label for="favcity2">Choose your favorite city?</label>
<select id="favcity2" name="favcity2">
<optgroup label="Asia">
  <option value="3">Delhi</option>
  <option value="4">Hong Kong</option>
  <option value="8">Mumbai</option>
  <option value="11">Tokyo</option>
</optgroup>
<optgroup label="Europe">
  <option value="1">Amsterdam</option>
  <option value="5">London</option>
  <option value="7">Moscow</option>
</optgroup>
<optgroup label="North America">
  <option value="6">Los Angeles</option>
  <option value="9">New York</option>
</optgroup>
<optgroup label="South America">
  <option value="2">Buenos Aires</option>
  <option value="10">Sao Paulo</option>
</optgroup>
</select>
```

### Buttons

```html
<input type="submit" name="submit" value="Submit Search">
<input type="reset" name="reset" value="Reset">
```

