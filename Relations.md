
# Defining Relationships
Relations are defined in model by overwriting initRelations() function


    protected function initRelations()
    {
        parent::initRelations();
    
        $this->belongsTo('Race');
        $this->belongsTo('User');
    }

## Relation methods list

        $this->belongsTo('User', $params = []);
        $this->hasMany('Users', $params = []);
        $this->HABTM('Users', $params = []);
        $this->morphTo('User', $params = []);
        $this->morphedByMany('User', $params = []);
        $this->morphToMany('User', $params = []);

## Relation methods parameters

