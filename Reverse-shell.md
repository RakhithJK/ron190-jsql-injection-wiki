The RCE security breach is a 2nd layer of attack vector next to SQL injection, moreover RCE provides a 3rd layer security concern : the reverse shell.

Revshell is a direct connection between you and the target, it allows system command execution similar to RCE but with closer affinity, like SSH but with no encryption nor authentication, though granting firewall bypass capacity.

> [!IMPORTANT]
> This content is delivered for education purpose and security concern, to use on a controlled environment.

> [!TIP]
> Share also your concern and add new techniques, open a pull request.

## Built-in socket without netcat

![image](https://github.com/user-attachments/assets/f8ea0822-425b-42e3-858f-92028dc35e35)

`💉jSQL` provides a built-in java socket that makes revshell creation really easy compared to what you do usually with external tools like netcat.

Like RCE the setup to create revshell is minimal : one single click.

## Connection direction

### Your client listens, the target connects

This requires first to listen on your side on a specific port, then to run a command on the target which connects back directly to your address on that port.

As the remote system has usually access to the web for system and security upgrades, it also connects back to your IP address without any firewall detection.

### The target listens, your client connects

The opposite direction than previous setup, first the RCE runs a command on the target that listens on a specific port, then you connect back to the target.

Though it's less probable to succeed as the route right back to the target from your IP address is more likely blocked by security measures like firewalls.

## Connection method

Default setup is the standard `bash`, however you can select multiple other types like `perl` or `python`, as the target can be limited by the packages installed in order to open the connection.

You can also experiment with new connection methods, add custom connection command to the panel Preferences and test it right away.
___
<div align=right>Previous topic: [[Exploit]], Next topic: [[Window]]</div>