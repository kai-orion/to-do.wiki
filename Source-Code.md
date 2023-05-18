# Source Code

## Goals
Goals功能的需要使用到**useGoal**、**useGoals**、**getGlobalGoalsList**。

```ts
var goals = useGoals("daily", [useGoal({title: "title"})])
globalGoals.push(goals.get())
```
通过useGoal()创建一个g元素，然后通过useGoals()创建一个gs对象，使用gs.push(g)向gs对象添加g元素。当gs对象的元素添加完毕，需要向全局gl对象添加gs对象，通过getGlobalGoals().push(gs)，当gs添加到gl后gl的数据会被保存到localStorage。

```
|`````````````````````|
|  GLOBAL_GOALS_LIST  |
|_____________________|
   |              |
   |              |
 |````|        |````|
 | gs |        | gs |
 |____|        |____|
   |
   | \
   |  \  \
   g   g   g
```

### useGoal
useGoal方法会返回一个新的Goal类型的对象。

```ts
type Goal = {
    id?: number
    title: string
    description?: string
    compeleted?: boolean
    date?: string
}
```

通常情况下，在useGoal后需要添加到Goals类型的容器中。

### useGoals
useGoals是一个包含了Goals容器的方法，它会返回一个GoalsInterface类型的对象。
这个对象的内部定义了一个Goals类型的容器，它存放了目标实例的所有的Goal类型的对象，内部容器通过get方法获取。

```ts
interface GoalsInterface {
    get(): Goals
    set(e: Goals): any
    currentGoal(): Goal | null
    currentIndex(): number
    currentDate(): string | null
    setCurrentCompeleted(): any
    push: any
    pushAll: any
}
```

|Method|Desc|
|:--|--:|
|get|返回对象内部的goals容器|
|set|将对象内部的goals容器替换为e|
|push|向内部容器添加一个Goal元素|
|pushAll|向内部容器添加一个Goals元素|

### getGlobalGoals
getGlobalGoals返回一个GlobalGoalsInterface类型的对象，通过get方法总会得到一个全局变量GLOBAL_GOALS_LIST，GLOBAL_GOALS_LIST是一个保存Goals类型的元素的容器。

```ts
interface GlobalGoalsInterface {
    get: () => Array<Goals>
    push: (e: Goals) => any
    remove: (index: number) => any
}
```