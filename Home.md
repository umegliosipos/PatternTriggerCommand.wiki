Welcome to the PatternTriggerCommand wiki!

# PatternTriggerCommand

## Overview
PatternTriggerCommand is a Windows service application that monitors specified folders for new or modified files matching configurable regex patterns. When a matching file is detected, the service automatically executes associated command scripts or applications, passing the file path as a parameter.

## Getting Started

### Installation
1. Compile the application using the provided Makefile:
   ```
   make
   ```
2. Install as a Windows service:
   ```
   PatternTriggerCommand.exe install
   ```
3. Configure the service by editing the configuration file (default: `C:\PTC\config.ini`)
4. Start the service from Windows Services management console

### Quick Command Reference
```
PatternTriggerCommand.exe install     # Install as Windows service
PatternTriggerCommand.exe uninstall   # Remove service
PatternTriggerCommand.exe test        # Run in console mode for testing
PatternTriggerCommand.exe status      # Show service status
PatternTriggerCommand.exe reset       # Clear processed files database
PatternTriggerCommand.exe reprocess <filename>  # Force reprocessing of a file
PatternTriggerCommand.exe config      # Create/update configuration
```

## Configuration

The default configuration file is located at `C:\PTC\config.ini`. The file uses an INI-style format with the following sections:

### [Settings] Section
```ini
[Settings]
MonitoredFolder=C:\Monitored
LogFile=C:\PTC\PatternTriggerCommand.log
DetailedLogFile=C:\PTC\PatternTriggerCommand_detailed.log
ProcessedFilesDB=C:\PTC\PatternTriggerCommand_processed.txt
DetailedLogging=true
```

- **MonitoredFolder**: Directory to monitor for files (created automatically if it doesn't exist)
- **LogFile**: Path to the main log file
- **DetailedLogFile**: Path to the detailed log file (contains verbose information)
- **ProcessedFilesDB**: Database file that tracks processed files to prevent reprocessing
- **DetailedLogging**: Enable/disable verbose logging (true/false)

### [Patterns] Section
```ini
[Patterns]
Pattern1=^doc.*\..*$|C:\Scripts\process_doc.bat
Pattern2=^invoice.*\.pdf$|C:\Scripts\process_invoice.bat
```

Each pattern entry follows the format:
```
PatternName=RegularExpression|CommandToExecute
```

- **RegularExpression**: A regex pattern to match filenames
- **CommandToExecute**: The command to run when a matching file is detected
  - The full file path is automatically passed as a parameter to this command

## How It Works

1. The service monitors the specified directory for file system changes
2. When a new file is created, renamed, or modified, the service checks if the filename matches any configured patterns
3. If a match is found and the file hasn't been processed before, the service executes the associated command
4. The file is marked as processed in the database to prevent duplicate processing
5. Detailed logs of all activities are maintained

## Service Behavior

### File Processing Flow
1. A file is detected in the monitored folder
2. The service checks if the filename matches any configured regex patterns
3. If a match is found, the service verifies the file isn't already in the processed files database
4. The service checks if the file is available (not locked by another process)
5. The associated command is executed with the file path as parameter
6. Upon successful command execution, the file is marked as processed

### Error Handling
- If a file is locked, the service waits for it to become available
- If command execution times out, the file is still marked as processed to prevent endless retries
- If the service is interrupted during execution, it handles cleanup gracefully
- Detailed logs help troubleshoot any issues

## Advanced Usage

### Using Alternative Configuration Files
```
PatternTriggerCommand.exe config C:\path\to\alternate-config.ini
```

### Testing Without Service Installation
```
PatternTriggerCommand.exe test
```
This runs the application in console mode, allowing you to see real-time output.

### Monitoring Multiple Directories
Create separate configuration files and run multiple instances of the service, each with a different configuration:

1. Create different configuration files (e.g., `C:\PTC\config-dir1.ini`, `C:\PTC\config-dir2.ini`)
2. Install multiple services with different names (requires code modification)

### Regular Expression Tips
- `^doc.*\..*$` - Matches filenames starting with "doc" with any extension
- `^invoice.*\.pdf$` - Matches filenames starting with "invoice" and ending with ".pdf"
- `.*\.csv$` - Matches any file with the ".csv" extension

## Troubleshooting

### Service Won't Start
- Check Windows Event Log for system errors
- Verify the account running the service has permissions to access configured directories
- Confirm the configuration file exists and is properly formatted

### Files Not Being Processed
- Check if pattern regex matches the filenames correctly
- Verify the command exists and is executable
- Look in the log files for specific error messages
- Run in test mode to see real-time processing information

### High CPU Usage
- Simplify regex patterns if possible
- Consider monitoring fewer files or using more specific patterns
- Increase the file check interval by modifying the code constant `FILE_CHECK_INTERVAL`

## Contributing
Contributions to the PatternTriggerCommand project are welcome! Please feel free to submit pull requests or open issues on GitHub.

## License
[MIT]