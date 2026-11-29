# Database Best Practices

- approaches
	- state based
	- migration based
- keep db in source control
	- primary source of truth
	- no changes shhould be allowed outside of source control
- schema
- reference data
- Can the app change this data?
	- if yes, it is [[Master data]]
	- if no, it is [[Reference data]]
- each dev should have own DB instance
- refactor DB frequently
	- keep domain code and db scheme in sync to avoid tech debt

## Overview: State based

- Set of create scripts as a snapshot

![[Pluralsight - Database Best Practices 2023-05-08 16.22.18.excalidraw]]

## Overview: Migration based

- plain SQL scripts or DSL

![[Pluralsight - Database Best Practices 2023-05-08 16.25.37.excalidraw]]

## Example: State-based

- using a `.sqlproj` 
- put this in a settings table
	- `name`
	- `value` - suggest int field. semver doesn't add value here
- add insert of version in `Script.PostDeployment.sql`
- make sure to bump with each change
- example: ==when change a column name==, make sure to use the ==refactor tool== (creates a refactoring file)
	- if you just change the field in the script, SSDT won't know how to transfer the data and publish will fail
- example: ==splitting name field into FN, LN==
	- SSDT cannot help with help with this since it requires transformation logic which cannot be generated
		- `Script.PreDeployment.sql` should capture the data
		- `Script.PostDeployment.sql` should fill out the new columns
- in pre deploy and post deploy
	- version check e.g. if @CurrentVersion < 5
	- or could check if the name field is present
		- BUT: version is more concise and is why we introduced versioning in the first place
- #terms: [[Data Motion]] - that's what transferring name data -> FN, LN is called
- have to mark nullable to create the field
	- 2 approaches to fix
		1. after deploying, change to not null
		2. change to not null in post deploy
	- (2) means the model is out of date
	- SSDT is not great with this kind of change
- example: ==extracting a user status table==
	- `User.Status` -> `StatusID`
	- steps
		1. Capture
		2. new field nullable
		3. transfer data
		4. bump version
		5. set to not null
- example: ==Reference Data==
	- new script `ReferenceData.sql` 
	- `if EXISTS... UPDATE ... else ... INSERT`
	- idempotent
	- add a reference to `PostDeploy`  with syntax `:r ReferenceData.sql`
- #terms [[Database Drift]]
	- any change to schema or reference data made outside of the normal delivery process

## Example: Migration based

- migrations must become immutable after deployment
- if there is an error in an already deployed migration, do not rollback
	- instead, create a compensatory migration
	- #terms this is called [[Rolling Forward]]
- lib `FluentMigrator`
	- write migrations in code -> compile time checking
	- can make `Up` and `Down` methods
	- class attribute `[Migration(1)]`
	- ⚠️ should never migrate down in prod. that's what compensatory migrations are for
	- Fluent Migrator doesn't handle sprocs so need to use `Execute` method
	- example: splitting name column with a single migration
		- create FN, LN
		- transfer
		- make not null
		- update sproc
	- rename primary email field `Rename.Column`
	- also need `Execute` for reference data
	- Enumeration of migrations: number vs timestamps

## Which approach to choose

- choose state based when
	- a lot of logic in the DB
	- large distributed team
	- a lot of sprocs
- choose migration based when
	- not much logic in DB
	- multiple prod dbs
		- e.g. with a redistributable application

## Building a DB versioning tool

- `VersionManager` class
	- `ExecuteMigrations()`
	- `GetCurrentVersion()`
		- check if settings table exists
		- create if needed (default to zzero)
		- get and return version in DB
- not sure why this isn't a wrapper / runner on (my paper notes didn't finish this thought... FluentMigrator maybe?)

## Refactoring Integration databases using evolutionary design

- #terms [[Integration Database]] is any DB that acts as a datastore for 2+ applications
	- point of coupling
	- cannot be refactored in the usual way
	- accumulate tech debt
- #terms [[Transition period]] is when you have old and new schema side by side
- example: ==Rename a field==
	- add a new field and setup transform between them
	- only delete when all apps have been updated
	- e.g. transform can be done with triggers

> [!note]
> 1. Refactor in small steps
> 2. Don't allow transition periods to overlap
> 3. keep transition periods short
> 4. integration tests at each step

- example: ==renaming the user table==
	- `User` -> `Customer`
	- `UserID` -> `CustomerID`
	- using a view called `User` to remain backwards compatible
	- migration: `02_RenameUser_begin.sql` has code to support both schemas
	- transition period
	- migration: `03_RenameUser_end.sql` delete the back compat code
	- NOTE: not all RDBMS support updatable views
- The overlap issue with transition periods only applies to the same object
	- e.g. renaming a column in another table doesn't count
- example: ==split name column==
	- ![[Pluralsight - Database Best Practices 2023-05-09 14.38.43.excalidraw]]
	- same convention
		- `04_SplitNameColumn_begin.sql`
		- `05_SplitNameColumn_end.sql`
- 📚 _Refactoring Databases: Evolutionary Design_ by Scott Amber & Pramodkumar Sadalage
