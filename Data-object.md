This is an example of the data object, along with the reach of this data.

simbapam.userdagentries
```
{
dagdoelbehaald: 0/1,
date: Date: (YYYY-MM-DDTHH-MM-SS.SSSZ),
eveningfeel: Number: (0-10) -1 if a user forgets to fill it in,
id: Number: unique id number,
morningfeel: Number: (0-10) -1 if a user forgets to fill it in,
pamscore: Number: (0-max reach) -1 when no data has been obtained,
pluspunten: Number: (0-max plus points: 38 in test data?),
startedmovingtime: null: (not being used),
startmovefeel: null: (not being used),
totaalpunten: Number: (0-max plus points: 125 in test data?),
username: String "username"
}
```

simbapam.pam_data
```
{
date: Date: (YYYY-MM-DDTHH-MM-SS.SSSZ),
light_activity: Number: of minutes of light activity (max 201 in testdata),
medium_activity: Number: of minutes of medium activity (max 121 in testdata),
heavy_activity: Numbe:r of minutes of heavy activity (max 61 in testdata),
pam_id: Number: Id of the pam tracker,
scores: Number: used to calculate the totalscore,
total_score: Number
}
```

simbapam.trofee
```
{
goalweek1: Number: goal of minutes activity,
goalweek2: Number: goal of minutes activity,
goalweek3: Number: goal of minutes activity,
goalweek4: Number: goal of minutes activity,
goalweek5: Number: goal of minutes activity,
goalweek6: Number: goal of minutes activity,
trofee1: Number: trophy obtained (1 = bronze, 2 = silver, 3 = gold),
trofee2: Number: trophy obtained (1 = bronze, 2 = silver, 3 = gold),
trofee3: Number: trophy obtained (1 = bronze, 2 = silver, 3 = gold),
trofee4: Number: trophy obtained (1 = bronze, 2 = silver, 3 = gold),
trofee5: Number: trophy obtained (1 = bronze, 2 = silver, 3 = gold),
trofee6: Number: trophy obtained (1 = bronze, 2 = silver, 3 = gold)
username: String "username"
}
```