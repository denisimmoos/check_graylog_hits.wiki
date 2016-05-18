# check_graylog_hits

## Usage:

`# ./check_graylog_hits.pl --minutes 30 --warning 20 --critical 40 -H 10.122.30.40 --json-file templates/check_graylog_hits/sshd_anomalies.json`

## --minutes

This parameter defines how many minutes from now the script will go back in time to look for saved messages in graylog.

## --warning / --critical

It will print out a warning or a critical if the defined numbers of hits are reached.

## --json-file

The JSON-File is fetched from graylog.

![Graylog](https://i.imgsafe.org/a7ab0f2.png)

In this example it will look for the following:

`sshd AND ( message:failed OR message:disconnecting )`


