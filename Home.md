#### Objective of Code Coverage:
* Gives confidence to make release decisions 
* To satisfy stakeholders. 
* To normalize team behavior. 
* To keep yourself honest.

#### To qualify as a static code analysis system, a product must:
* Scan code without executing that code
* List security vulnerabilities after scanning
* Validate code against industry best practices
* Provide recommendations on where and how to fix issues

#### Line coverage vs Branch Coverage
*** Line coverage: ** 
* Line Coverage - The percent of lines executed by this test run.
* measures how many statements you took (a statement is usually a line of code, not including comments, conditionals, etc). 
* Branch coverages:  checks if you took the true and false branch for each conditional (if, while, for). You'll have twice as many branches as conditionals.
* Branch Coverage - The percent of branches executed by this test run.

### Metrics
* Statement coverage ( weak indicator)
* Branch coverage ( much better indicator): Need to test across a comprehensive set of inputs

##### Example-1: 
```
public int getNameLength(boolean isCoolUser) {
    User user = null;
    if (isCoolUser) {
        user = new John(); 
    }
    return user.getName().length(); 
}
```
##### Explanation:
If we call this method with isCoolUser set to true, you get 100% statement coverage. Sounds good? NOPE, there's going to be a null pointer if you call with false. However, you have 50% branch coverage in the first case


##### Example-2
```
if(cond) {
    line1();
    line2();
    line3();
    line4();
} else {
    line5();
}
```
##### Explanation:
If test only exercises the cond being true and never runs the else branch you have:
4 out of 5 lines covered
1 out of 2 branches covered


#### Coverage Gives
* Confidence

#### Practical sense we have set 
* Thresholds 





### Referemnces:
* https://stackoverflow.com/questions/90002/what-is-a-reasonable-code-coverage-for-unit-tests-and-why