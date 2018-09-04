From parent issue:

For me I have problems with bad form design and don't see anything on the webguide about it. There is a trend to not use labels on fields and to just use placeholders. Once there is data in the field you can no longer see what the field is for. This less-usable design especially for someone like me that use Chrome autofill to populate name, address, etc. The autofill will sometimes not correctly fill. If there is no label I cannot tell if Chrome but the correct data in. I don't know the implications for a blind or partially sighted person is, but I can imagine the lack of an aria-label or the low-contrast placeholder text being an issue.

It might be 'opinionated' but I think we can spell out some good form design suggestions to make things more usable.

Goals

Easy to use with keyboard only
Easy to identify fields
Fields that fit the content
Appropriate feedback on limits and errors.
Some ways to accomplish those goals

Labels on every field
Labels properly linked to field with markup
Proper label markup for Checkboxes/radio buttons {I would like some research on that because I still don't know}
Text counters on textareas
Width of fields should match expected content. I've seen many dropdowns where I could not see the values.
Match fields to expected data type. Example: Credit card expiration month. On the cards it is always numbers, but I've seen dropdowns that spell out the month so I have to THINK which month is "04". Also see crazy limits on field like Email Address: "Cannot be longer than 50chars" when the email spec is 254 chars.
I could go on and on about bad form design but I think a curated list of bad/good would be great. Not UCSB specific like colors and footers, but still good info in one place.