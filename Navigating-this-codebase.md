_Unless you're doing a very trivial change to this application, I really recommend reading everything in this wiki to gain a holistic understanding of how `manage-frontend` works._

### Just a few thoughts for navigating this repository...

* efforts have been made to have detailed PR descriptions, so it's recommended to use the brilliant 'blame' feature of GitHub to trace back through the **commits** that led up to the lines of code you might be changing, then clicking the PR number, e.g. #430...
![image](https://user-images.githubusercontent.com/19289579/86157465-5abd3e80-baff-11ea-8f59-c69caa17a7be.png)
...to get to the [hopefully] juicy and insightful PR description.

* using an IDE is strongly advised, as this application leans on the type-system a fair bit and clicking through to type definitions as well as clicking back and forth between function declarations and their usages is super useful - I find IntelliJ to be superior in this regard (due to the model it builds during indexing, of the code and its relationships)

* in terms of where to begin, usually the best place to start will be `app/client/components/user.tsx` (see [wiki/Client-side-routing](https://github.com/guardian/manage-frontend/wiki/Client-side-routing)) as this is where all the top level client-side routes are defined, often created in loops over [_Product Types_](https://github.com/guardian/manage-frontend/wiki/Product-Types) as well as the nesting that represents the hierarchal ['Flows'](https://github.com/guardian/manage-frontend/wiki/Client-side-'Flows'), from there you can fan-out/drill-down to pretty much everything
