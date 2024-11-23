## Automated Testing

Run the `test` Gradle task.

## Manual Testing

### Using Multiple Configurations

Pass the following arguments to run multiple instances.

Location A:

	--data-dir=./data2

Location B:

	--data-dir=./data3

## User Acceptance Testing

### Create a location

- run the installer
- run Xeres
- confirm the firewall requester if it pops up (Allow)
- enter Foo as profile name
- click Create
- the main window should show up

### Create another location

- open a PowerShell window
- cd appdata\local\Xeres
- .\Xeres.exe --data-dir=c:\bar
- enter Bar as profile name
- click Create
- the main window should show up

### Connect both locations

- in Foo click the copy ID to clipboard button
- in Bar, click Add Peer and paste the ID, then click Add
- click the copy ID to clipboard button
- in Foo, click Add Peer and paste the ID, select the local IP address in the Addresses field the then click Add
- both locations should connect together

### Send a message

- in Foo, click on the Contacts tab
- select Bar in the list
- click the Chat button
- move the messaging window slightly to the left
- type "hello" then press enter
- a window should open in Bar
- type "hey" from Bar
- the message should appear in Foo

### Create a chat room

- in Foo, click on the Chats tab
- click the create chat room button
- enter Test as name and Anything as topic, click Create
- select the Test chat room
- in Bar, click on the Chats tab
- wait for it to appear in Public, it can take a while
- unroll the Public tree, use the contest menu in Test and select Join
- unroll the Subscribed tree, select Test
- enter "hello" in the chat room, press enter
- the message should appear in Foo
