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

- Duration of voting process in days. Min value is 1 day.