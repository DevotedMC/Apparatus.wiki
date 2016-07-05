# Apparatus entity

Contains following entities:
- NameLayer Groups
- Roles
- Plots
- Laws (including taxes)
- Banks

## NameLayer Groups

Apparatus could contain any number of groups but limited by some value specified in config.

### How group could be added to Apparatus

Group could be added to Apparatus only by owner of the group.
Group could be accepted to Apparatus by decision of voters. If voter is only one and is the same as owner of transited group - then decision about accepting is approving automatically.
After group transited to Apparatus - then only owner of this group is Apparatus, all other members of the group are removed.

### How group could be removed from Apparatus

It could be removed only by voters' decision.

## Roles

Role allows to assign set of permissions to player.

There are allowed creation of following custom named roles:
- Group Manager, requires one or more groups associated
- Land Manager, requires one or more groups associated

Custom named role could be created by any voter.

Following roles will be automatically created:
- Bank Director
- Bank Manager
- Plot Owner

### Group Manager

Such role could be granted or revoked to player only by voters' decision.
Player assigned to this role has ADMINS rank for roles associated with the group.

### Land Manager

Such role could be granted or revoked to player only by voters' decision.
Player assigned to this role has MODS rank for roles associated with the group.
Also player could setup/remove plots which belongs to this Apparatus.
Owned plots could not be removed by Land Manager.

### Bank Director

Such role could be granted or revoked to player only by voters' decision.
Each bank will have its own Bank Director role.
Player assigned to this role has MODS rank for bank's group and MODS rank for ATM's group and can setup and remove bank block and ATM blocks.

### Bank Manager

Such role could be granted or revoked to player only by voters' decision.
Each bank will have its own Bank Manager role.
Player assigned to this role has MODS rank for ATM's group and can setup and remove ATM blocks.

### Plot Owner

Look at 'Plots' section for more details.

## Plots

Plots could be created by player with role 'Land manager' by putting 2 noteblocks on the same Y level and left clicking one of noteblocks with redstone dust - will be created plot in rectangle shape (to determine rectangle used 2 last put noteblocks).
Noteblocks could be removed after plot created.

If any block in the plot is left clicked by sign item - will be shown details of this block.

Plot's ownership could be granted to player either by voters' decision or by doing steps specified in the law (for example by buying plot - player could become owner).
Player which is owning plot - has 'build' permission to all Apparatus' bastions placed in this plot.

Plot ownership could be specified in laws as requirement of how to become voter.

It is possible to specify so that bastioned plot could be build only using groups which belongs to Apparatus.
This will provide more control to the plot from government's side.

## Laws

Law is the set of rules which are specifying life cycle of Apparatus.

Following rules are allowed:

- Is secret ballot used. Default value is 'Yes'.
- Duration of nomination during election. Min value is 1 day. Default value is 2 days.
- Duration of 'accept new voter' voting process in days. Min value is 1 day. Default value is 4 days.
- Duration of 'kick voter' voting process in days. Min value is 1 day. Default value is 4 days.
- Duration of 'accept new law' voting process in days. Min value is 1 day. Default value is 4 days.
- Duration of 'revoke law' voting process in days. Min value is 1 day. Default value is 4 days.
- Duration of 'grant role' voting process in days. Min value is 1 day. Default value is 4 days.
- Duration of 'revoke role' voting process in days. Min value is 1 day. Default value is 4 days.
- Allowed or not allowed to complete voting process if this is not quiz and number of voters who voted for one of choices is more than 50% of total voters (which voted or not voted at the moment). Default value is 'Allowed'.
- Allowed or not allowed voting right for pearled player. Default value is 'Allowed'.
- Min percent of votes needed to accept new voter. Default value is 50%.
- Min percent of votes needed to kick voter. Default value is 50%.
- Min percent of votes needed to accept new law. Min value is 50%. Default value is 50%.
- Min percent of votes needed to accept revoke law. Min value is 50%. Default value is 50%.
- Min percent of votes needed to grant role to some player. Default value is 50%.
- Min percent of votes needed to revoke role from some player. Default value is 50%.
- Max number of simultaneous 'voting processes' one voter could propose on referendum. Min value is 1. Default value is 1.

Law could be created by any voter and then proposed on referendum.

TODO: need to add rules about plots and banks.

## Voting

There are following types of voting:
- Referendum
- Election
- Quiz

Any voter could initiate voting process.

Any voting always has one more choice - 'do not support this voting'.
If number of votes for this choice is at least 50% then such voting is considered as not valid.

### Referendum

Referendum could be initiated to vote for the following:
- Accept new voter
- Kick voter
- Accept new law
- Revoke law
- Grant role to some player(s)
- Revoke role from some player(s)

### Election

Could be initiated by any voter for electing someone to proposed role.

Election process split to 2 stages:

1. Nomination - when any voter could nominate them self for this appointment

2. Voting - when voters voting for candidacy

### Quiz

Could be initiated by any voter just for informative purpose - so see what option voters prefer.