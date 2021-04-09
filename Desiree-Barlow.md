## Purpose

Loggin is the act of recording events that occur in our software, in the simplest case, to a single log file.

A transaction log is a file of the communications between a system and the users of that system, or a data collection method that automatically captures the type, content, or time of transactions made by a person with that system.

Signals offers single implementation for the Logging aspect out of the box:
* Signals.Aspects.Logging.NLog

Only one implementation can be active at a time.

### How to use

When we implement any type of process a logger is automatically injected in the process context. Every time there is a failed result or an exception in some process, the faulted result is logged automatically.
```cs
public class MyProcess : BusinessProcess<VoidResult>
{
    /// <summary>
    /// Authenticate process
    /// </summary>
    /// <returns></returns>
    public override VoidResult Auth()
    {
        return Ok();
    }

    /// <summary>
    /// Validate process
    /// </summary>
    /// <returns></returns>
    public override VoidResult Validate()
    {
        return Ok();
    }

    /// <summary>
    /// Handle process
    /// </summary>
    /// <returns></returns>
    public override VoidResult Handle()
    {
        // add data in log instance to describe the log entry
        var log = new LogEntry();

        Context.Logger.Trace(log);
        Context.Logger.Info(log);
        Context.Logger.Warn(log);
        Context.Logger.Fatal(log);

        return Fail(); // will write an info with failed result in log
    }
}
```

Other more manual way of using the logger is through the ```ILogger``` instance.
```cs
public class MyClass
{
    public void LogData()
    {
        var logger = SystemBootstrapper.GetInstance<ILogger>();

        // add data in log instance to describe the log entry
        var log = new LogEntry();

        logger.Trace(log);
        logger.Info(log);
        logger.Warn(log);
        logger.Fatal(log);
    }
}
```

### Configuration

We configure the logging aspect by using an instance of ```Signals.Aspects.Logging.Configurations.ILoggingConfiguration``` which we pass in the ```ApplicationBootstrapConfiguration``` instance (web or background) at startup.

### Properties explanation

### ConsoleLoggingConfiguration
* ```MessageTemplate```: Log message template. Default ```"${longdate} ${logger} ${message}${exception:format=ToString}"```

### DatabaseLoggingConfiguration
* ```Host```: Ip address or host name of the database
* ```Database```: Database name
* ```TableName```: Logs table name
* ```Username```: Database username
* ```Password```: Database password
* ```DataProvider```: Database driver type. Default DataProvider.SqlClient

### FileLoggingConfiguration
* ```MessageTemplate```: Log message template. Default ```"${longdate} ${logger} ${message}${exception:format=ToString}"```
* ```MaxArchiveFiles```: Number of maxinum days and number of files to be retained. Default 90
* ```LogFileDirectory```: Path to log files. Default ```"${basedir}"```
