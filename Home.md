# check_graylog_hits

## Usage:

`# ./check_graylog_hits.pl -H hostname --minutes 30 --warning 20 --critical 40  --json-file templates/check_graylog_hits/sshd_anomalies.json`

## -H / --hostname

The hostname the script will lookup messages for.
This is not necessarily the graylog server.

> The graylog server is configured with the $Options{'graylog_ip'} inside the check_graylog_hits.pl script.

## --minutes

This parameter defines how many minutes from now the script will go back in time to look for saved messages in graylog.

## --warning / --critical

It will print out a warning or a critical if the defined numbers of hits are reached.

## --json-file

The JSON-File is fetched from graylog.

![Graylog](https://i.imgsafe.org/a7ab0f2.png)

In this example it will look for the following:

`sshd AND ( message:failed OR message:disconnecting )`


## Configuration in icinga2

> object CheckCommand "check_graylog_hits" {
>         import "plugin-check-command"
>         command = [ PluginDir + "/check_graylog_hits/check_graylog_hits.pl"  ]
>         arguments = {
>                 "-H"            = "$graylog_hits_address$"
>                 "--minutes"     = "$graylog_hits_minutes$"
>                 "--warning"     = "$graylog_hits_warning$"
>                 "--critical"    = "$graylog_hits_critical$"
>                 "-J"            = "$graylog_hits_json_file$"
>         }
>         vars.graylog_hits_address = "$address$"
>         vars.graylog_hits_minutes = 60
> }

 
