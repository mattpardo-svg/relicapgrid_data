Repository: C:\dev\rao_prototype_gitlab, branch feature/review-fixes.
Same rules as before. No commit, no push.

1. src/rao/run_profile.py: revert the line
     _DEFAULT = globals().get("_DEFAULT", object())
   and its comment back to
     _DEFAULT = object()
   Then fix the cause in tests/test_rao_exception_logging.py, case
   "optional_memory": do not reload the real run_profile module. Load a
   separate copy of src/rao/run_profile.py under a different module name
   (importlib.util.spec_from_file_location + module_from_spec, with the
   failing psutil import), check its warning and default_rss_reader(),
   and leave sys.modules["run_profile"] untouched.
   Verify: run tests\test_rao_exception_logging.py and
   tests\test_rao_run_profile.py together in ONE pytest call, in both
   orders. All must pass, with
   test_without_psutil_the_time_is_logged_with_one_warning unchanged.

2. tests/test_rao_review_stages.py: replace the hard-coded 52 with the
   number of cases taken from the matrix case list that run_matrix.py
   uses (import or read it the same way the script does).

Re-run the targeted files, then write the delta again:
  git diff > C:\dev\gate_runs\step0_fix2_diff.txt
and show git diff --stat in chat.
