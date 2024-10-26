### Database

|-> Class|Type|Count|
|--|--|--|
|[DatabaseInstance](#databaseinstance)|agg|0..*|

### DatabaseInstance

|-> Class|Type|Count|
|--|--|--|
|[Database](#database)|assoc|1|
|[Property](#property)|comp|0..*|

### Property

|-> Class|Type|Count|
|--|--|--|
|[DatabaseInstance](#databaseinstance)|agg|0..1|

### DatabaseQuery

|-> Class|Type|Count|
|--|--|--|
|[Database](#database)|assoc|1|
|Query|agg|1|
|[DatabaseInstance](#databaseinstance)|agg|0..*|

### DatabaseInfLoadQuery

|-> Class|Type|Count|
|--|--|--|
|[DatabaseQuery](#databasequery)|comp|1|
|[DatabaseInstance](#databaseinstance)|agg|0..*|

### User

|-> Class|Type|Count|
|--|--|--|
|[DatabaseInstance](#databaseinstance)|inher|-|
|[Image](#image)|comp|0..1|
|[Facility](#facility)|comp|0..1|
|[Notification](#notification)|comp|0..*|
|[EventAssociation](#eventassociation)|comp|0..*|

### Image

|-> Class|Type|Count|
|--|--|--|
|[DatabaseInstance](#databaseinstance)|inher|-|

### Notification

|-> Class|Type|Count|
|--|--|--|
|[DatabaseInstance](#databaseinstance)|inher|-|
|[Event](#event)|agg|0..1|
|[User](#user)|agg|1..2|

### Facility

|-> Class|Type|Count|
|--|--|--|
|[DatabaseInstance](#databaseinstance)|inher|-|
|[User](#user)|agg|1|
|[Image](#image)|comp|0..1|
|[Event](#event)|comp|0..*|

### EventAssociationQueryModifier

|-> Class|Type|Count|
|--|--|--|
|[Database](#database)|assoc|1|
|[EventAssociation](#eventassociation)|agg|0..*|
|[Notification](#notification)|assoc|0..*|
|[Event](#event)|assoc|1|
|[User](#user)|assoc|0..*|

### EventAssociation

|-> Class|Type|Count|
|--|--|--|
|[DatabaseInstance](#databaseinstance)|inher|-|
|[Event](#event)|agg|1|
|[User](#user)|agg|1|
|[EventAssociationQueryModifier](#EventAssociationQueryModifier)|assoc|1|

### Event

|-> Class|Type|Count|
|--|--|--|
|[DatabaseInstance](#databaseinstance)|inher|-|
|[EventAssociationQueryModifier](#EventAssociationQueryModifier)|assoc|0..*|
|[Facility](#facility)|agg|1|
|[DatabaseQuery](#databasequery)|assoc|0..*|
|[User](#user)|assoc|0..*|
|[EventAssociation](#eventassociation)|comp|0..*|



