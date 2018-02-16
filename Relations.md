
# Defining Relationships
Relations are defined in model by overwriting initRelations() function

`    
   protected function initRelations()
   {
        parent::initRelations();
    
        $this->belongsTo('Race');
        $this->belongsTo('User');
    }
`

