# Telescope Processing Operations

## General Startup Guide

This describes how to start everything needed for the Telescope processing pipeline. If only one machine has gone down (e.g. `thor`...) then these instructions will need to be adapted as some things can remain running on other machines.

Commands are assumed to be run on `loki` unless otherwise mentioned.

~~~
ssh loki
sudo -u telescp su - telescp
~~~
(this is aliased to `gotele` for `alistair`)

### Start marinda

~~~
screen -S marinda
cd /usr/local/pkg/marinda/
marinda-gs

Ctrl-a Ctrl-c
cd /usr/local/pkg/marinda/
marinda-ls
~~~

### Start marinda on thor

~~~
ssh thor
gotele
screen -S marinda
cd ~telescp/marinda/conf
marinda-ls
~~~

### Start marinda on odin

~~~
ssh odin
sudo -u telescp -b /home/telescp/bin/odin-start-marinda.sh
~~~

### Queue any leftover capture files on odin

~~~
ssh odin
sudo -u telescp /home/telescp/bin/submit-all-archived.sh
~~~

### Start the capture archiver on odin

~~~
ssh odin
sudo -b /home/telescp/bin/wdcap-archive.san-us.sh
~~~

### Start capture process on odin
**Note: Currently we are running the tracemq version of wdcap: (/home/alistair/tracemq/bin/wdcap)**

~~~
ssh odin
sudo /usr/local/pkg/wdcap/bin/wdcap -c /usr/local/pkg/wdcap/conf/wdcap-san-us.conf
~~~

### Start capture-retrieval

~~~
screen -S capture-retrieval
capture-marinda-retrieval.rb 2>&1 | tee /scratch/log/capture-retrieval/capture-retrieval.log
~~~

### Start beanstalk

~~~
screen -S beanstalkd
/usr/local/pkg/beanstalkd/bin/beanstalkd -l 192.172.226.3
~~~

### Start tsmq-broker

~~~
screen -S tsmq
tsmq-broker -l 3600
~~~

### Start carbon cache daemons on ion

~~~
ssh ion
carbon-cache-all start
~~~

### (Re)start metric receivers on ion
These **must** be restarted if beanstalk is restarted

~~~
ssh ion
screen -S grecv
metric-receiver-beanstalk.rb --carbon-port=2004 --carbon-instance=a
metric-receiver-beanstalk.rb --carbon-port=2104 --carbon-instance=b
metric-receiver-beanstalk.rb --carbon-port=2204 --carbon-instance=c
metric-receiver-beanstalk.rb --carbon-port=2304 --carbon-instance=d
~~~

### Start tsmq-server on ion

~~~
ssh ion
screen -S dbats
tsmq-server -b tcp://192.172.226.3:7400 -l 3600 -t dbats -f updatable -p /scratch/caida/dbats/darknet.ucsd-nt.dbats
~~~

### Start apache on ion

~~~
ssh ion
apachectl start
~~~

### Start flowtuple processing

~~~
screen -S corsaro
corsaro-marinda-process.rb 2>&1 | tee -a /scratch/log/corsaro/corsaro.alpha.log
Ctrl-a Ctrl-c
corsaro-marinda-process.rb 2>&1 | tee -a /scratch/log/corsaro/corsaro.bravo.log
~~~

~~~
screen -S corsaro-historical
corsaro-marinda-process.rb --historical 2>&1 | tee -a /scratch/log/corsaro/corsaro.alpha.log
Ctrl-a Ctrl-c
corsaro-marinda-process.rb --historical 2>&1 | tee -a /scratch/log/corsaro/corsaro.bravo.log
Ctrl-a Ctrl-c
corsaro-marinda-process.rb --historical 2>&1 | tee -a /scratch/log/corsaro/corsaro.charlie.log
Ctrl-a Ctrl-c
corsaro-marinda-process.rb --historical 2>&1 | tee -a /scratch/log/corsaro/corsaro.delta.log
~~~

### Start charthouse telescope processing

~~~
screen -S report
report-marinda-process.rb --bigarray 2>&1 | tee -a /scratch/log/corsaro/report-realtime.alpha.log
Ctrl-a Ctrl-c
report-marinda-process.rb --bigarray 2>&1 | tee -a /scratch/log/corsaro/report-realtime.bravo.log
~~~

~~~
screen -S report-historical
report-marinda-process.rb --historical 2>&1 | tee -a /scratch/log/corsaro/report-historical.alpha.log
Ctrl-a Ctrl-c
report-marinda-process.rb --historical 2>&1 | tee -a /scratch/log/corsaro/report-historical.bravo.log
Ctrl-a Ctrl-c
report-marinda-process.rb --historical 2>&1 | tee -a /scratch/log/corsaro/report-historical.charlie.log
Ctrl-a Ctrl-c
report-marinda-process.rb --historical 2>&1 | tee -a /scratch/log/corsaro/report-historical.delta.log
~~~

### Start log processing

~~~
screen -S log-processing
wdcap-log-process.rb 2>&1 | tee -a /scratch/log/log-process/wdcap-log-process.log
~~~

### Start loki-thor archiver

~~~
screen -S thor-archiver
thor-marinda-archive.rb 2>&1 | tee -a /scratch/log/archiver/thor-archiver.log
Ctrl-a Ctrl-c
thor-marinda-archive.rb 2>&1 | tee -a /scratch/log/archiver/thor-archiver.bravo.log
~~~

### Start loki cleanup daemon

~~~
screen -S loki-cleanup
loki-marinda-cleanup.rb 2>&1 | tee -a /scratch/log/archiver/loki-cleanup.log
~~~

### Start carbon caches on charthouse

~~~
sudo /usr/local/pkg/graphite/bin/carbon-cache-all start
~~~

### Start memcached on charthouse

~~~
sudo memcached -l 127.0.0.202 -u www -m 4096 -I 128m -d
~~~

### Start apache on charthouse
**Note: You will need the SSL password to start apache**

~~~
sudo apachectl start
~~~

### Start collectd on thor
sudo collectd

### Start nersc archiver daemons on loki (as alistair)

~~~
screen -S nerscd
start_nersc_marinda_put.sh alpha
Ctrl-a Ctrl-c
start_nersc_marinda_put.sh bravo
~~~

### Start historical processing daemons on thor

~~~
gotele
screen -S report-historical
report-marinda-process.rb --historical 2>&1 | tee -a /db/logs/telescp/corsaro/report-historical.alpha.log
Ctrl-a Ctrl-c
report-marinda-process.rb --historical 2>&1 | tee -a /db/logs/telescp/corsaro/report-historical.bravo.log
Ctrl-a Ctrl-c
report-marinda-process.rb --historical 2>&1 | tee -a /db/logs/telescp/corsaro/report-historical.charlie.log
Ctrl-a Ctrl-c
report-marinda-process.rb --historical 2>&1 | tee -a /db/logs/telescp/corsaro/report-historical.delta.log
~~~

***

## thor.caida.org Startup Guide [deprecated]

~~~
sudo -u telescp su - telescp
~~~

### Start marinda

~~~
screen -S marinda
cd marinda/conf
marinda-gs

Ctrl-a Ctrl-c
cd marinda/conf
marinda-ls
~~~

### Start capture-retrieval

~~~
screen -S capture-retrieval
/usr/local/pkg/telescp/bin/capture-marinda-retrieval.rb 2>&1 | tee /db/logs/telescp/capture-retrieval.log
~~~

### Start beanstalk

~~~
screen -S beanstalkd
/usr/local/pkg/beanstalkd/bin/beanstalkd -l 192.172.226.8
~~~

### (Re)start metric receivers on ion

~~~
screen -xd grecv
~~~
kill each one and restart, or in separate windows:
~~~
metric-receiver-beanstalk.rb --carbon-port=2004 --carbon-instance=a
metric-receiver-beanstalk.rb --carbon-port=2104 --carbon-instance=b
metric-receiver-beanstalk.rb --carbon-port=2204 --carbon-instance=c
metric-receiver-beanstalk.rb --carbon-port=2304 --carbon-instance=d
~~~

### Start reporting/flowtuple processing on thor

~~~
screen -S edgard
/usr/local/pkg/telescp/bin/corsaro-marinda-process.rb 2>&1 | tee -a /db/logs/telescp/corsaro/corsaro-processor.alpha.log
Ctrl-a Ctrl-c
/usr/local/pkg/telescp/bin/corsaro-marinda-process.rb 2>&1 | tee -a /db/logs/telescp/corsaro/corsaro-processor.bravo.log
Ctrl-a Ctrl-c
/usr/local/pkg/telescp/bin/corsaro-marinda-process.rb 2>&1 | tee -a /db/logs/telescp/corsaro/corsaro-processor.charlie.log
~~~

(Exit from su - telescp)

### Start carbon caches on charthouse
sudo /usr/local/pkg/graphite/bin/carbon-cache-all start

### Start collectd on thor
sudo collectd

### Start nersc archiver daemons (as alistair)

~~~
screen -S nerscd
/usr/local/pkg/telescp/bin/start_nersc_marinda_put.sh alpha
Ctrl-a Ctrl-c
/usr/local/pkg/telescp/bin/start_nersc_marinda_put.sh bravo
~~~