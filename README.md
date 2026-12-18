Answers to your questions:

1. Zip discovery: keep _find_unique_zip_by_prefix in run_pipeline.py,
   unchanged, and keep both calls in main() at today's points (CGM zip
   before load, NCP zip at today's point after the initial load flow).
   main() passes the found paths to the adapter: the CGM zip path to the
   network-loading method, the NCP zip path to the method that extracts
   and classifies the NCP files. The adapter does not search for files
   and does not call back into run_pipeline. No discovery callable is
   passed. Record in decision 225: zip discovery stays in main() until
   the input-format switch step, where it moves into the adapter.

2. Maps still needed by the deferred reads (unit_of_machine, the
   TapChanger map, and anything else the 3b reads need): the adapter
   builds them at today's point and keeps them. For 3a only, it exposes
   them through clearly named methods that main() uses for the deferred
   reads. Mark each one with a short comment "used until step 3b".

3. Header read at run_pipeline.py:1159-1162 (ncp_loader.py:207-216): give
   it its own port method, called at exactly that point. No earlier
   caching.

4. Logger: moved messages keep the logger name "run_pipeline".

Now continue phase 1 and write the full plan in chat (items 1-9 of the
task), then stop. Do not change any file yet.
