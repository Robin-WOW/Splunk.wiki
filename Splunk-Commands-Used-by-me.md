|tstats earliest(_time) as etime, latest(_time) as ltime where index="...." | convert ctime(etime), ctime(ltime)

|timechart span=1d sum(b) as bytes
| eval GB=round(bytes/1024/1024/1024,2)

