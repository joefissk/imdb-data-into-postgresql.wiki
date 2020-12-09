At the time of this writing (December 2020) there are 7 datasets available from IMDb, and together they weigh just under one GiB. They decompress out to just under 6 GiB.

The instructions provided here presume recent versions (meaning, not deprecated or past their end-of-life) of PostgreSQL server, FreeBSD, and/or a GNU Linux platform.

For instance:
> I'm using PostgreSQL 13 on FreeBSD 12.2 in a KVM (kernel virtual machine) as the database server and Devuan Beowulf in a KVM as a desktop workstation. The KVMs are running on Gentoo Linux hosts. The TSV files get decomressed to a Debian 10 installation to be prepared for SQL import.

Also, be aware that I'm not a REGEXP Olympic medalist. The commands used here are effective in producing the desired end result. If you feel compelled to condense all of this into a single one-liner, that's great. However, my goal here is to share something I did that _works_, so I could quickly move on to playing Database Man.