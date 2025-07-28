The text field type has a specific feature that none of the other fields have; it can be exploded into multiple subfields. This feature is relevant for fields where the value consists of multiple elements that you want the user to enter separately. The feature includes:

- The field will be split into the subfields on the transcription form, e.g. day, month, and year for collecting date.
- Users will add the different elements to each respective subfield, e.g. day to the day subfield etc.
- The value will be saved as *one value* in the database, i.e. the different elements will be combined with a separator of your choosing.

	Example:
	
	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/text_field_exploded.png?raw=true" width=50%/>

<br>

### Guide: Adding a new text field

1. 	Under the Admin drop-down menu, click on "Fields".

1. 	Click the plus sign in the top right corner.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field.png?raw=true"/>
	<br><br>

1. 	Fill out the "Name" of the field. This is an internal value and will not be displayed on the platform.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_name.png?raw=true" width=50%/>
	<br><br>
	
1. 	Select "text" from the "Type" drop-down menu.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_type_text.png?raw=true" width=50%/>
	<br><br>

1. 	If you want to use the "Explode into subfields" feature, follow the steps below. If not, skip it step 6-8 and move on to step 9.

1. 	In the "Explode into fields" field, add the name you want to use on the transcription form for each subfield separated by the separator you want to be used when the elements are combined and the value is saved. Example; for collecting date, if you add "Day-Month-Year", the names for the subfields will be "Day", "Month", and "Year", and when combined they will be separated by "-".

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_explodefields.png?raw=true" width=50%/>
	<br><br>
	
1. 	Add the separator to the "Separator" field.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_separator.png?raw=true" width=50%/>
	<br><br>

1. 	In the "Elements save direction", choose in which order you want the elements in the subfields to be combined and saved. If you choose "direct", the order will be the same as how you wrote it in the "Explode into fields" field. If you choose "reverse", the order will be reversed, e.g. "Day-Month-Year" will be saved as "Year-Month-Day".

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_savedirection.png?raw=true" width=50%/>
	<br><br>

1. 	Select if you want the value entered in the field to be autocompleted or not from the "Autocomplete" drop-down menu. The "Autocomplete" feature will try to match new user entries with previously submitted values, presenting these values to the user in a drop-down list. This feature is suitable for fields where you expect repeated values across specimens within the same project.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_autocomplete.png?raw=true" width=50%/>
	<br><br>

1. 	If you want a list of options for the user to choose from, you can add a list to the "Options" box. Each option should be separated by a linebreak. If you combine this feature with the "Explode into subfields" feature, make sure to match the format of each option with the format you used in the "Explode into fields" field, i.e. the same number of elements in the same order and with the same separator.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_options.png?raw=true" width=50%/>
	<br><br>

1. 	Select if you want the field to be required or not from the "Required" drop-down menu. Required fields are marked on the transcription form by a "*" next to the name of the field. All required fields need to be filled out in order for the user to submit.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_required.png?raw=true" width=50%/>
	<br><br>

1. 	Select if you want a "Deducted" check box next to the field on the transcription user interface. Users can tick off this box if they need to interpret the information on the label in order to submit a value for that field.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_deducted.png?raw=true" width=50%/>
	<br><br>

1. 	Select if you want the field to be able to accept multiple values or not from the "Multiple values" drop-down menu. If "yes" is selected, users will be able to submit multiple values for a single field. An example is the submission of multiple collector names.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_multiplevalues.png?raw=true" width=50%/>
	<br><br>

1. 	Select the minimum user level for this field from the "Minimum user level" drop-down menu. By choosing different minimum user levels for fields that are used on the same project, you can control that only users with an appropriate level of experience can submit values for more challenging fields.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_userlevel.png?raw=true" width=50%/>
	<br><br>

1. 	Add the name of the field you want displayed on the platform in "Name to display". There are separate "Name to display"-boxes for the different languages on the platform. Add the name for all the available languages.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_nametodisplay.png?raw=true" width=50%/>
	<br><br>

1. 	Click "Question" and add a leading question for the field, e.g. "What is the locality?". Add this for all the available languages.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_question.png?raw=true" width=50%/>
	<br><br>

1. 	Click "Text" and add an appropriate text for the field. The text will be available by clicking a drop-down arrow on the transcription form, and it will be displayed below the question. A text could include instructions such as "Please identify the label in the image on the left and transcribe the locality information verbatim in the field below. If no locality information is available on the label, choose "No information".". Add this for all the available languages.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_text.png?raw=true" width=50%/>
	<br><br>

1. 	Click "Helper" and add a helper text for the field. The helper text could include a definition or explanation of what kind of information this field covers, including specific examples to make this clear to users. The helper text is available as a pop-up box when clicking the "?" icon next to the field name on the transcription form. Add this for all the available languages.

	<img src="https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/add_field_helper.png?raw=true" width=50%/>
	<br><br>

1. 	Click "Submit".