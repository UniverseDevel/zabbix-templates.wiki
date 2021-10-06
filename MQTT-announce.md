Hi,

my shelly plug is behind a home router, no direct access from internet and i can setup a zabbix proxy.
So i have to use the mqtt templates. but

> Template requires regular publishing of payload "announce" to topic "shellies/command" for Shelly devices to collect their data and publish them to broker in "shellies/*/info" topic.

First i wanted to solve this by a cron. simply...
Later i got an idea how to use zabbix for this. I added a custom "fake" check to send the announce message:

`UserParameter=mqtt.pub[*],/usr/bin/mosquitto_pub -h mqtt_server_ip -t "$2" -u "$3" -p "$4" -m "$5" && echo "OK"`

(currently the mqtt server ip is hardcoded. The $1 paramter is mqtt broker host from zabbix, but need to convert the right format... i skipped this, because i have one mqtt server)

And created a dummy item to call this "check" (X sec update interval, 0 history/trend):

`mqtt.pub[{$MQTT_BROKER_HOST},shellies/{$MQTT_DEVICE_ID}/command,{$MQTT_BROKER_USER},{$MQTT_BROKER_PASS},announce]`

With this, i can configure the update interval in zabbix, and no need a third party (=cron) to send the command.

Suggestion made by Elbandi (https://github.com/UniverseDevel/zabbix-templates/issues/1#issue-1010060805)