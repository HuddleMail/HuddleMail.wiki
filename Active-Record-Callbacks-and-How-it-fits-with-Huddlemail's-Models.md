### Active Record Callbacks
For logic that deals with models, callbacks should be used. http://guides.rubyonrails.org/active_record_callbacks.html 
  
We will need to use callbacks for when users are deleted
* --will have to delete all distribution group the user has.
  
When adding recipients 
* --check that the email is already in the DB
* --check that the public key entered matches what is already in the DB
* --update public key if it doesn't match
  
When a distribution group is deleted 
* --will have to delete associations related to it 