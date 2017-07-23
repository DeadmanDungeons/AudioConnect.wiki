## Overview

**Note:** AudioConnect uses sane defaults which means that handling permission nodes is unnecessary for normal use. By default, all players have access to user commands, and all OP's have access to admin commands. But the permission nodes are available to provide more control if you need it.

All permission nodes are currently used for controlling access to plugin commands.  

**Root Node:** `audioconnect.*` or `audioconnect.all`  
**Default:** op  
**Command:** All Commands

## User Command Permissions

Permission nodes for user commands

**Parent Node:** `audioconnect.user.*` or `audioconnect.user.all`  
**Default:** everyone  
**Command:** All User Commands

| Node                       | default  | command        |
| -------------------------- | -------- | -------------- |
| audioconnect.user.connect  | everyone | `/ac connect`  |
| audioconnect.user.mute     | everyone | `/ac mute`     |
| audioconnect.user.unmute   | everyone | `/ac unmute`   |
| audioconnect.user.register | everyone | `/ac register` |

## Admin Command Permissions

Permission nodes for admin commands

**Parent Node:** `audioconnect.admin.*` or `audioconnect.admin.all`  
**Default:** op  
**Command:** All Admin Commands

| Node                      | default | command      |
| ------------------------- | ------- | ------------ |
| audioconnect.admin.send   | op      | `/ac send`   |
| audioconnect.admin.list   | op      | `/ac list`   |
| audioconnect.admin.verify | op      | `/ac verify` |
| audioconnect.admin.import | op      | `/ac import` |
| audioconnect.admin.reload | op      | `/ac reload` |
