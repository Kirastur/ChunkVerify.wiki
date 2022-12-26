# Overview
This object represejts a chunkverify job. You must execurte the chunkverify with the API functions "performVerify" or "addJobToQueue". All statistic counters are readable during and after the chunkverify process. To generate an instance of this object, you wold normally user the API-function "createChunkInfoWorld".

public ChunkInfoWorld(Plugin plugin, World world, ConfigSection configSection) {
public World getWorld() {
public ConfigSection getConfigSection() {
public boolean isRunning() {
public ChunkInfoPhase getPhase() {
public ChunkInfoBorder getBorder() {
public Instant getStartTime() {
public Instant getEndTime() {
public int errorCount() {
public int scannedCount() {
public int generatedCount() {
public int analyzedCount() {
public int insideCount() {
public int newChunkCount() {
public int size() {
public List<ChunkInfoElement> getChunkInfoElements() {
public int getFrameSize() {
public ChunkInfoElement findChunkInfoElement(int chunkX, int chunkZ) {
public void cancel() {
