All tasks will be assigned to epics in JIRA. 
So please, if you are going to work with some task - look at he epic and commit it in epic branch.

For example, you are going to make some database changes. 

1. Open git bash
2. Go to project directory
3. Checkout branch which is needed(e.g. git checkout -b database-improvements origin/database-improvements (or without -b flag, if you already worked with the branch))
4. Update it to the current status(e.g. git pull --rebase)
5. Do some work
6. Commit changes. Commit message should look like Issue-# Message(e.g. "STAFF-4. User table is enriched with new columns")
7. Make sure, that nobody pushed to the current branch(e.g. git pull --rebase)
8. Resolve conflicts, if needed.
9. Push your commit to the remote branch(e.g. git push origin database-improvements)