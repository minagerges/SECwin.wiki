### Command parameters

SECwin - "Simple Event Correlator" Windows integration.

SECwin is a UI application, below commands are for advanced usage.

	SECwin.exe /param1 /param2 ...

	/console			 Attachs a console for debug/trace messages output
	/update				 Runs update and output to console
		SEC|SECwin|all		 (Required)
		checkonly	 	 (Optional) Runs update Check only and output to console

	/debug			 	 Attaches current process to debugger
		wait		 	 (Optional) Does not perform a debugger break, rather waits for a debugger to be attached within 2 minutes.

	/install			 Installs SECwin, If using binary only assuming you have Perl already installed,
		destination	 	 (Optional) destination of SECwin install path, default: "Program Files\SECwin\"
				 	 NB. On first launch SEC will be downloaded.

	/uninstall		 	 Uninstalls SECwin service, not recommended if MSI package was installed.
		clean	 	 (Optional) deletes SECwin folder and registry key recursivly

**NB: If install fails with exception requesting to visit ([This](http://go.microsoft.com/fwlink/?LinkId=155569)) microsoft article, right click SECwin.exe file and click "Unblock" then run installation.