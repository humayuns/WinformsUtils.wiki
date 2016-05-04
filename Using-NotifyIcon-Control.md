It is useful control to show a Tray Icon and a Balloon Tip in Windows Forms projects.

Here is sample code on how to use it.

`NotifyIcon1.ShowBalloonTip(1, "test", "test", ToolTipIcon.None)`

:bulb: **Tip:** It is import to set an icon for it before using. That can be done using following code.

`NotifyIcon1.Icon = Me.Icon`

<script src="https://gist.github.com/humayuns/6383c142b3bf62c779855d741a7d9bfd.js"></script>