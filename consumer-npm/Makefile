# all should ignore pre/post install scripts and possible more ?

# should fail all install as not vers available before that date
.PHONY: test1
test1:
	- npm install pmhp-dep-a@1.0.0 --save-exact
	- rm -rf node_modules
	- rm package-lock.json
	npm install --before=2026-01-03T19:20:55.760Z

# should install dep-b v1.0.0 regardless of newer vers available
.PHONY: test2
test2:
	- npm install pmhp-dep-a@1.0.0 --save-exact
	- rm -rf node_modules
	- rm package-lock.json
	npm install --before=2026-01-04T19:20:55.760Z

# add a new dep from scratch.. we should get dep-b v1.0.0
.PHONY: test3
test3:
	- npm uninstall pmhp-dep-a
	- rm -rf node_modules
	- rm package-lock.json
	npm install pmhp-dep-a --save-exact --before=2026-01-04T19:20:55.760Z

# add a new dep from scratch.. we should get newest dep-a and dep-b
.PHONY: test4
test4:
	- npm uninstall pmhp-dep-a
	- rm -rf node_modules
	- rm package-lock.json
	npm install pmhp-dep-a --save-exact

# verify config
.PHONY: test5
test5:
	npm config ls

# pkg cooldown of X amount of time
PKGAGELIMIT := $(shell node -e "console.log(new Date(Date.now() - 14*24*60*60*1000).toISOString())")
.PHONY: test6
test6:
	- npm install pmhp-dep-a@1.0.0 --save-exact
	- rm -rf node_modules
	- rm package-lock.json
	npm install --before="$(PKGAGELIMIT)"