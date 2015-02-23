# Implmentation Specific Caveats

* Any new pass has to ensure that the check_ret is not added to any function matching _recfi_wrap, this change has been made for two and multi
* The wrapper pass has to run before the cfi pass