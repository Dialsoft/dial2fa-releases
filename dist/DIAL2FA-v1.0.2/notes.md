
> After a lockout ends, one typing mistake no longer locks the account again

- **Fixed: locked again after one wrong code.** The count of failed logons stayed
  at the limit when a lockout ended, so the next failed logon locked the account
  for the full time again. The count now starts over once the lockout has ended,
  and it takes the number in **Lockout after** (5 by default) to lock it again.

Your settings, codes and users stay as they are.

