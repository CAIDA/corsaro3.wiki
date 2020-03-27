Here's a copy of the python script I've been using to automate running `corsaroftmerge` and uploading the results to swift. It's pretty rough and would need plenty of modifications for production, but it'll make a good starting point for writing the production version.

I've been invoking it through cron as follows:
    
    10 * * * * . /home/limbo/swiftcreds; python /home/limbo/swiftupload.py

So, once per hour (at XX:10), it loads up my swift credentials into environment variables, then runs the script.

The script itself is:

```python
    #!/usr/bin/python2

    import time, glob, os, wandio, sys, subprocess
    import logging, logging.handlers

    calltime = time.time()

    mlog = logging.getLogger("swiftupload")
    mlog.setLevel(logging.INFO)

    hdlr = logging.handlers.SysLogHandler(address = "/dev/log")
    mlog.addHandler(hdlr)

    mergejobs = {}

    # TODO hard-coded location from my test setup
    for f in glob.glob("/home/limbo/avro/swiftdevfull-*.flowtuple.avro--*"):
        stats = os.stat(f)

        # If the file has been modified recently, assume it is still being written to
        if calltime - stats.st_mtime < (6 * 60):
                continue

        # use ftmerge to create a single combined file
        mergedname = "--".join(f.split("--")[:-1])

        if mergedname not in mergejobs:
                mergejobs[mergedname] = []
        mergejobs[mergedname].append(f)

    for k,v in mergejobs.iteritems():

        mlog.info("Creating merged file %s from -> %s" % (k, v))

        skip = False
        if os.path.isfile(k):
                # Assume someone is already performing this merge?
                continue
        for inp in v:
                if not os.path.isfile(inp):
                        # These files have already been merged while we
                        # were iterating through this loop
                        skip = True
                        break

            if skip:
                continue

        subprocess.call(['/usr/local/bin/corsaroftmerge', '-l', 'syslog', '-o', k] + v)

        if not os.path.isfile(k):
                mlog.info("Failed to create merged flowtuple file '%s'" % (k))
                break

        basename = k.split("/")[-1]
        sp = basename.split('-')

        ts = int(sp[1])
        ds = sp[0]

        t = time.gmtime(ts)

        objname = "datasource=%s/year=%04u/month=%02u/day=%02u/%s.%u.flowtuple.avro" % (ds, t[0], t[1], t[2], ds, ts)

        mlog.info("Uploading flowtuple file (%s => %s)" % \
                        (k, objname))

        # TODO this is the container for testing flowtuple uploads, replace with proper container for production
        wandio.swift.upload(k, "telescope-ucsdnt-flowtuple-test", objname)

        # delete all interim files
        for part in v:
                os.remove(part)
        os.remove(k)

    mlog.info("Swift uploading complete")
```
