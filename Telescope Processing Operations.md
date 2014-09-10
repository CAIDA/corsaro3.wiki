# Telescope Processing Operations

## loki.caida.org Startup Guide

~~~
sudo -u telescp su - telescp
~~~

### Start marinda

~~~
screen -S marinda
cd /usr/local/pkg/marinda/
marinda-gs

Ctrl-a Ctrl-c
cd /usr/local/pkg/marinda/
marinda-ls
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