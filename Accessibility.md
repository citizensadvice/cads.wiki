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
 

