Steps to execute when releasing a new version of FuelPHP

## Github activities:
1. Go through all code, and remove everything marked as deprecated for the new version. If not marked with a version or not removed, mark it for removal in the next version.
2. Run all unit tests defined on the current develop branch, validate and make corrections if needed.
3. Create the changelog, or complete it, based on the commit logs.
4. Branch the current develop to master for all framework repo's (fuel, core, docs, auth, oil, orm, email, parser).
5. Add the changelog to fuel/fuel CONTRIBUTING.md in the new master repo.
6. Add the new version to the docs download page.
7. Remove the '-dev' suffix from the Fuel::$version and the Docs version number in master.
8. Tag the new version.
9. Create a fuelphp-version zip file from master, and upload it to the website.
10. Add the new zip file to the download page on the website.
11. Change the variable data so the button on the homepage gets updated too.
12. Branch the current develop to the new develop, make the new develop repo's current.
13. Bump the Fuel::$version and the Docs version number.

## Minor release updates:

1. Steps 1 to 3 as above.
2. Merge the current develop back into the latest master.
3. Change the dependencies in the composer back from "dev-1.x/develop" to "1.x.*"
   see https://github.com/fuel/core/issues/1987
4. Steps 6 to 13 as above.

## website activities:

1. Create a new blog post for the new release.
2. Verify and update contributer info on the about page.
3. Check and update the features page if needed.
4. Update docs.fuelphp.com and dev-docs.fuelphp.com.
5. Bump the current release version in Pyro variables, and update the link to the zip.
6. Make the release blog page public and announce it to the world!
7. Send out a tweet...