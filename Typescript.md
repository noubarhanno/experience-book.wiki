# Introduction

This handbook will include all topics, explanation about typescript and configuration guides

***

## problems
In this section, i will list down all issues that I faced in my code and give a solution to it

### window is not defined
in my react library where i set `lib` attribute to `ES2015` i got an error when i tried to use `window` that it is not defined

***solution***
add to tsconfig.json
```json
{
  compilerOptions: {
     "lib": ["ES2015", "DOM"]
  }
}
```

by adding `DOM` typescript was able to identify window