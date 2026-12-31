# =============================================================================
# www/Makefile - update every git-based site in this directory with one command
# =============================================================================
#
# USAGE (run from this directory, as root)
#   make          Show this help.
#   make list     Print the repos that "make pull" will update.
#   make pull     Run "git pull --ff-only" in each repo, then fix file owners.
#
# HOW IT WORKS
#   1. It finds repos by looking for "*/.git". That is every directory directly
#      under this one that is a git clone. It does not search deeper.
#      To add a site, "git clone" it here. No Makefile edit is needed.
#      Directories with no .git (docs, recipes, site) are skipped.
#   2. For each repo it runs "git pull --ff-only".
#      --ff-only means git only fast-forwards. If the repo has local commits or
#      the history diverged, the pull fails. Git never makes a merge commit
#      and never overwrites local work.
#   3. One failed repo does not stop the others. The target prints
#      "One or more pulls failed." and exits 1 after all repos are tried.
#
# WHY ROOT
#   The root user holds the GitHub SSH key (~/.ssh/github_docker-host-01) that
#   private repos here need. The slm user does not have access to them.
#
# WHY "-c safe.directory=..."
#   The repos belong to slm. Git refuses to run as root in a repo that another
#   user owns ("dubious ownership"). The -c flag allows this one repo for this
#   one command only. It does not change any git config file.
#
# WHY "chown -R" AFTER EACH PULL
#   A pull as root can create root-owned files inside the repo. Later pulls by
#   slm would then fail. After each pull, the target sets every file in the repo
#   to the owner and group of the repo's top directory.
#
# OUTPUT
#   Each repo gets a header, the indented git output, and one status line:
#   up to date, updated, or failed. A summary line closes the run.
#   Color is on only when output goes to a terminal. Set NO_COLOR=1 to turn it
#   off.
#
# LIMITS
#   - It pulls the branch each repo already has checked out.
#   - It does not touch repos in deeper directories.
#   - Repos with uncommitted changes that conflict with the pull will fail.
#     Fix those by hand.
#   - The "chown" step runs only when you are root.
# =============================================================================

REPOS := $(patsubst %/.git,%,$(wildcard */.git))

.DEFAULT_GOAL := help
.PHONY: help list pull

help: ## Show this help
	@if [ -t 1 ] && [ -z "$$NO_COLOR" ]; then c=1; B=$$(printf '\033[1m'); Z=$$(printf '\033[0m'); \
	else c=0; B=; Z=; fi; \
	printf '\n%swww: update every git-based site in this directory%s\n\n' "$$B" "$$Z"; \
	printf '  Finds each repo (a folder with a .git directory) under\n'; \
	printf '  %s and runs "git pull --ff-only" in it.\n' "$(CURDIR)"; \
	printf '  Repos that cannot fast-forward fail and the rest still run.\n'; \
	printf '  Run as root. The root user has the GitHub key these repos need.\n\n'; \
	printf '%sUsage:%s make <target>\n\n%sTargets:%s\n' "$$B" "$$Z" "$$B" "$$Z"; \
	awk -v c="$$c" 'BEGIN {FS = ":.*## "} \
	  /^[a-z]+:.*## / { \
	    if (c) printf "  \033[1;36mmake %-5s\033[0m %s\n", $$1, $$2; \
	    else   printf "  make %-5s %s\n", $$1, $$2 }' $(MAKEFILE_LIST)

list: ## Print the repos that "make pull" updates
	@for d in $(REPOS); do printf '  • %s\n' "$$d"; done

pull: ## Run git pull --ff-only in every repo
	@if [ -t 1 ] && [ -z "$$NO_COLOR" ]; then \
	  B=$$(printf '\033[1m'); D=$$(printf '\033[2m'); R=$$(printf '\033[1;31m'); \
	  G=$$(printf '\033[32m'); Z=$$(printf '\033[0m'); \
	else B=; D=; R=; G=; Z=; fi; \
	n=0; up=0; cur=0; bad=0; \
	printf '%sUpdating %s repos in %s%s\n\n' "$$B" "$(words $(REPOS))" "$(CURDIR)" "$$Z"; \
	for d in $(REPOS); do \
	  n=$$((n+1)); \
	  printf '%s▶ %s%s\n' "$$B" "$$d" "$$Z"; \
	  out=$$(git -c safe.directory="$(CURDIR)/$$d" -C "$$d" pull --ff-only 2>&1); rc=$$?; \
	  if [ -n "$$out" ]; then \
	    printf '%s' "$$D"; printf '%s\n' "$$out" | sed 's/^/    │ /'; printf '%s' "$$Z"; \
	  fi; \
	  if [ $$rc -ne 0 ]; then \
	    bad=$$((bad+1)); printf '  %s✘ failed%s\n\n' "$$R" "$$Z"; \
	  elif printf '%s' "$$out" | grep -q 'Already up to date'; then \
	    cur=$$((cur+1)); printf '  %s✔ up to date%s\n\n' "$$G" "$$Z"; \
	  else \
	    up=$$((up+1)); printf '  %s✔ updated%s\n\n' "$$G" "$$Z"; \
	  fi; \
	  if [ "$$(id -u)" -eq 0 ]; then chown -R "$$(stat -c %u:%g "$$d")" "$$d"; fi; \
	done; \
	printf '%s%s repos%s: %s updated, %s up to date, ' "$$B" "$$n" "$$Z" "$$up" "$$cur"; \
	if [ $$bad -gt 0 ]; then printf '%s%s failed%s\n' "$$R" "$$bad" "$$Z"; exit 1; \
	else printf '0 failed\n'; fi
