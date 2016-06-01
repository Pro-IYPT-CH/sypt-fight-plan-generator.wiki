# Participant
* (ID)
* FirstName
* LastName
* Gender
* DateOfBirth
* Email
* Institution
* Food
* YearOfGraduation

# Juror
* (ID)
* FirstName
* LastName
* Gender
* Email
* Institution
* Experience
* PossibleChair
* Type (0:postgraduate, 1:formerparticipant, 2:student, 3:coach, 4:industry)

# Staff
* (ID)
* FirstName
* LastName
* Gender
* Email
* Food
* PossibleFA
* Function

# OtherPerson
* (ID)
* FirstName
* LastName
* Gender
* Email
* Food

# Team
* (ID)
* Name (max. 40 Characters)
* Members [Array of ParticipantByID] (length between 2 and 4)

# Jury
* (ID)
* Chair [Single JurorByID]
* Members [Array of JurorByID] (min: 4)

# Problem
* (ID)
* Name
* Description
* Year
* ProblemNumber (between 1 - 17)

# Room
* (ID)
* Name
* MaxNumberOfTeams
* SuitableForLargeAudiences

# Tournament
* (ID)
* Year
* StartDate
* EndDate
* Venue
* Rounds [Array of RoundByID] (usually 3)
* FinalRound [Single Round]

# TimeSlot
* (ID)
* StartDateTime
* EndDateTime

# Round
* (ID)
* Fights [Array of FightByID]
* TimeSlots [KeyValue]
* RoundNumber (Unqiue within tournament, starts at 1)
* isFinal

# Fight
* (ID)
* Teams [Array of TeamByID] (2-4)
* Stages [Array of StageByID] 
* Jury [Single Jury]
* Room [Single Room]



