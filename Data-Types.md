**Participant**
* (ID)
* FirstName
* LastName
* Gender
* DateOfBirth
* Email
* Institution
* Food
* YearOfGraduation

**Juror**
* (ID)
* FirstName
* LastName
* Gender
* Email
* Institution
* Experience
* PossibleChair
* Type (0:postgraduate, 1:formerparticipant, 2:student, 3:coach, 4:industry)
* ParticipantAffiliation \[Array of Participants\]

**Staff**
* (ID)
* FirstName
* LastName
* Gender
* Email
* Food
* PossibleFA
* Function

**Dani**
* (ID)
* FirstName (Static: Däneli)
* LastName (Static: Keller)
* Gender (Static: Unclear)
* Email (Static: dk@sypt.ch)
* Food (Static: Meat Only)
* PossibleFA (Static: false)
* Function (Static: all)

**OtherPerson**
* (ID)
* FirstName
* LastName
* Gender
* Email
* Food

**Team**
* (ID)
* Name (max. 40 Characters)
* Members \[Array of Participants\] (length 2 or 3)

**Jury**
* (ID)
* Chair \[Single Juror]
* Members \[Array of Jurors\] (min: 4)

**Problem**
* (ID)
* Name
* Description
* Year
* ProblemNumber (between 1 - 17)

**Room**
* (ID)
* Name
* MaxNumberOfTeams
* SuitableForLargeAudiences

**Tournament**
* (ID)
* Year
* StartDate
* EndDate
* Venue
* Rounds \[Array of Rounds\] (usually 3)
* FinalRound \[Single Round]
* TeamPoints \[KeyValue\] (Key:Team, Value: Sum of points)
* ParticipantPoints \[KeyValue\] (Key:Participant, Value: Sum of points)
* ParticipantPresence  \[KeyValue\] (Key: Participant ID, Value: Array of TimeSlots)
* JurorPresence  \[KeyValue\] (Key: Juror ID, Value: Array of TimeSlots)
* StaffPresence  \[KeyValue\] (Key: Staff ID, Value: Array of TimeSlots)
* Teams \[Array of Teams]
* ProblemAssignment \[KeyValue\] (Key: Participant ID, Value: Problem ID, unique problem within team)

**TimeSlot**
* (ID)
* StartDateTime
* EndDateTime

**Round**
* (ID)
* Fights \[Array of Fights]
* TimeSlots \[KeyValue]
* RoundNumber (Unique within tournament, starts at 1)
* isFinal

**Fight**
* (ID)
* Teams \[Array of Teams\] (two to four)
* Stages \[Array of Stages\] 
* Jury \[Single Jury]
* Room \[Single Room]
* FightAssistant \[Single Staff]

**Stage**
* (ID)
* Reporter \[Single Participant]
* Opponent \[Single Participant]
* Reviewer \[Single Participant]
* ReporterGrades \[KeyValue\] (Key:JurorID, Value:1-10)
* OpponentGrades \[KeyValue\] (Key:JurorID, Value:1-10)
* ReviewerGrades \[KeyValue\] (Key:JurorID, Value:1-10)