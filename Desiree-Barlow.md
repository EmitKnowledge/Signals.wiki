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

