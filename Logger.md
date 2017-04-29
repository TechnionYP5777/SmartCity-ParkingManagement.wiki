In order to log the things happening in our program, we decided to implement and use a looger.
We decided to use Java standard logger.
The log levels define the severity of a message. The Level class is used to define which messages should be written to the log.

The following lists the Log Levels in descending order:
* SEVERE (highest)
* WARNING
* INFO
* CONFIG
* FINE
* FINER
* FINEST

While writing the code, we can determine what level of looging we what, be defining to the looger to log only certain level, and above. For example, if in a certain class we want to log INFO, WARNING and SEVER, we can write:
LOGGER.setLevel(Level.INFO);
and that would be it, without the need to go over the code and iliminate unwanted messages, since this definition might change again in the future.

When a messege is logged, a Handler will take action. The two standard handlers are:
* ConsoleHandler: Write the log message to console
* FileHandler: Writes the log message to file
Log levels INFO and higher will be automatically written to the console.
We used FileHandler in order to save data backward in case of need.

Each handler’s output can be configured with a formatter. The two standard formatters are:
* SimpleFormatter: Generate all messages as text
* XMLFormatter: Generates XML output for the log messages

After you ran your program you need to Refresh your project in Eclipse (or check the file system directly) to see the files in the Package Explorer view.