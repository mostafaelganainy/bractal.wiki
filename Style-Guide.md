Since we take our code quality as serious as Functional & UI QA. I would like to introduce the following updates.

Code reviews would be done strictly according to a number of guidelines.

So, to reduce the Pull Request comments cycles. Following is what we will use as guideline as a beginning :

1. Clean Code book (Very simple and quick read)
2. Airbnb style guide (https://github.com/airbnb/javascript). It's an EXTREMELY important read. Although the Eslint tool, will catch all things in the guide, it's super important that you familiarize yourself, with Airbnb reasoning for why you should follow each rule, and different ways to get around each.
3. Our guide below

* All folder names should be camelCase
* All component names should be in PascalCase
* Community isn't on the same page regarding the *.jsx extension. Check the following two links :
  * [Airbnb](https://github.com/airbnb/javascript/pull/985)
  * [Facebook](https://github.com/facebook/create-react-app/issues/87#issuecomment-234627904)
  * We take the side of "No .jsx". Since it absolutely make no difference in our case. PLUS, relay compiler would ignore *.jsx files completely.
All method definitions inside all Components MUST use the ES6 arrow notation and MUST NOT USE .bind(this)
Never submit a pull request, while errors are thrown in browser console.
Always do a smoke test on most project tabs, before submitting a pull request
Always, close the app, and refetch, compile relay, then start testing, before submitting a pull request
Always, do a pull from the development branch, before submitting the pull request
Use z-index wisely (No 1000s !!)
To import other files from the same module, it’s recommended to use relative imports
To import other files from other modules, it’s recommended to use absolute imports
Get rid off semantic ui, in all views (Except in the CoreUI)
Generalize icons loading/usage 
Write all State and Props explicit at function’s top
Always start paths to assets with “/“
Always make components, a Single Responsibility components
Always extract components to higher level or lower level, whenever a components is responsible for more than one thing
Make sure that level of granularity inside components make sense
Heave logic (Other than UI), should be done outside the components itself
Don’t use the constructor. Instead consider :
Defining state directly
Using arrow notation instead of binding
Init state from props, in ComponentDidMount or ComponentWillMount
In extremely rare cases, you might want to fallback to memorization and similar techniques. (Only do this after deep discussion with the team lead)
Whenever a component could be generic. Write it generic, with Countries dropdown as an example (Unless agreed upon avoiding that explicitly with Team Lead)
Max 100 lines per file
Never, eslint-disable (Without a very good reason)
Whenever you have to eslint-disable, always make this disable for a specific rule. Not for everything.
Never submit code with console.log (Without a very good reason)
Justify workaround and hacks in comments (Apparently, this should only be done in the very rare cases, and after discussion with the Team Lead, with TODO, written on top of it, or reference to the article or URL, that explains why you did it)
Imports :
React
3rd Party
~/modules (Core & Other modules)
~/modules (current module)
Relative (Same dir)
Relative imports should be only done for files in same folder
For CSS Layout, use the following in order :
CSS Grids
CoreUI/LayoutHelpers
FlexBox as a styled component
All props & state refs inside render functions must be declared at top
CSS props order :
Major Layout/positioning  :
display, Width, height, visibility, position, overflow, z-index, transform, text-align
Local positioning :
Left, top, bottom, right, margin, padding
Flex-X
flex-direction, flex-grow.....etc
Aesthetics :
Color, background color, opacity, font-X
Border and border-X
Others :
Transition, content….etc
Never use short or cryptic names
We always try to use font-awesome whenever possible
Any new form input required, should be added first as a Tcomb template
Use the following form for Long/Convoluted ternary operations (Specially inside components) :
? (
) : (
)
Use the following for conditional rendering :
{ VAL &&
    < …. />
}
If conditional rendering will result in convoluted code, it MUST be moved a separate function or component. 
Avoid nesting conditional rendering