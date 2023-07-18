# Cealgull App Roadmap

## Abstract

Here we record some pending (not necessary) development plans, for example, fixing some bugs, improve the project structure and adding awesome features.

Attention: You shall never delay a plan that are essentially necessary for the entire project system. In other words, if the bugs will definitely destroy the App in some way, or future development must rely on some changes behind, you should try to submit your code ASAP, rather than record the plan here.

Last but not least, happy coding~ :)

## Importance

Multiple levels of importance are defined here. Importance is a metric to classify and prioritize the recorded plans.

1. CRM Platform: The plan requires urgent attention. It need to be completed soon, or no one will be able to successfully use our App. This kind of plans may refer to some core features or components in our software system. **Try to not delay this kind of plans. Complete it immediately!**

2. High priority: The plan can definitely affect the future development, therefore it need to be done soon. It always refer to wide-ranging refactoring (including interface rewrite), implementation of some important components, dependency declaration, _etc_. In most cases, the future plans that depends on it should also be delayed.

3. Medium priority: The plan will not (or probably not) affect the future development, but can improve user experience. For our App, more friendly UI, compatible styles and new features (that are not so important) can be included. Moreover, vulnerable APIs that may result in potential bugs should be considered.

4. Low priority: The plan has noting to do with the App logic, nor the future development. For example, code styling, variable renaming, a narrow-ranging refactoring (that will not affect the exported interface), _etc_. This kind of plan can be delayed until those with higher priority are all done. However, you shall never forget them when an awesome idea come up. Record them here.

## Structure

### High

- [ ] Implement basic forum data structure. Our App need to maintain some entities at the frontend, and even need to persist the data into users' devices. Like backend, we need to implement entity definitions and their dedicated repositories.

- [ ] Refactor: add a _features_ folder to manage all relative logic for a single feature. For example, the _features_ directory may contain a sub-directory named _authentication_, which contains _hooks_, _services_ and _components_ to implement the feature.

### Medium

- [ ] Rename: `*.d.ts` -> `*.ts`. `*.d.ts` files are used to provide TypeScript type information for **modules written in JavaScript**.

## Bug

### Medium

- [ ] Fix: types of [bip44](src/utils/bip/tools.ts) tool function. Function `deriveKey` returns the private key of `Uint8Array` type, but the type is declared as `Buffer`. Generally they are interchangeable, but some methods in their prototype are different. For example, `Buffer.toString` is more powerful for converting the date into different format (base64, hex and so on).

## Feature
