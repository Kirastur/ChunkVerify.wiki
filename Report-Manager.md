# Overview
The Report Manager is responsible for delivering the chunkverify progress and result back to the user. There are two different types: The "Log Generator" builds a singlie-line progress report of the chunkverify job. The "Report Generator" builds a multi-line summary report after the chunkverify job has finished.

# API functions
### replaceLogGenerator
    public void replaceLogGenerator(LogGenerator newLogGenerator)
Replace the default log generator with a custom one.

### replaceReportGenerator
    public void replaceReportGenerator(ReportGenerator newReportGenerator)
Replace the default report generator with a custom one.

### buildProgressInfo
    public String buildProgressInfo(ChunkInfoWorld chunkInfoWorld)
Get a progress info. The intend is to call this report periodically and print it out to the console.

### logFinishInfo
    public String logFinishInfo(ChunkInfoWorld chunkInfoWorld)
Get a finish info. The intend is to call this once after the job has finished and print it out to the console.

### generateReport
    public List<String> generateReport(ChunkInfoWorld chunkInfoWorld)
Get a summary report after the job has finished. This multiline log can be written to a dedicated logfile or printed out to the console.

### printReport
    public void printReport(ChunkInfoWorld chunkInfoWorld) throws ChunkVerifyException
Get a summary report after the job has finished and write it to a file in the plugin's directorty.
