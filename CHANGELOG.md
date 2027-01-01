# Changelog

All notable changes to [moddle-xml](https://github.com/bpmn-io/moddle-xml) are documented here. We use [semantic versioning](http://semver.org/) for releases.

## Unreleased

___Note:__ Yet to be released changes appear here._

* `FIX`: keep prefixed attributes in default namespace ([#94](https://github.com/bpmn-io/moddle-xml/pull/94))
* `CHORE`: require `Node >= 22.12` ([#94](https://github.com/bpmn-io/moddle-xml/pull/94))
* `DEPS`: update to `saxen@14.0.0` ([#94](https://github.com/bpmn-io/moddle-xml/pull/94))

### Breaking Changes

* Require `Node >= 22.12`. Node 18 and 20 are no longer supported.

## 13.3.0

* `FIX`: prefix elements on export if their default namespace got overridden ([#88](https://github.com/bpmn-io/moddle-xml/pull/88))
* `FIX`: ignore `xmlns` conflicting with the element namespace on export, and warn ([#88](https://github.com/bpmn-io/moddle-xml/pull/88))
* `FIX`: keep `xmlns=""` on export ([#88](https://github.com/bpmn-io/moddle-xml/pull/88))
* `FIX`: keep prefix of generic attributes on export, also if created via API ([#92](https://github.com/bpmn-io/moddle-xml/pull/92))
* `FIX`: keep attributes that re-use a well-known prefix for another namespace ([#87](https://github.com/bpmn-io/moddle-xml/issues/87))
* `FIX`: keep namespace of attributes with re-declared prefix on export ([#91](https://github.com/bpmn-io/moddle-xml/pull/91))
* `FIX`: improve export performance with many attributes ([#96](https://github.com/bpmn-io/moddle-xml/pull/96), [`GHSA-5c89-2xq9-8cph`](https://github.com/bpmn-io/moddle-xml/security/advisories/GHSA-5c89-2xq9-8cph))
* `FIX`: improve export performance with nested namespaces ([#95](https://github.com/bpmn-io/moddle-xml/pull/95), [`GHSA-5c89-2xq9-8cph`](https://github.com/bpmn-io/moddle-xml/security/advisories/GHSA-5c89-2xq9-8cph))

## 13.2.0

* `CHORE`: improve parsing performance with nested namespaces
* `DEPS`: update to `saxen@13.0.0`

## 13.1.0

* `CHORE`: improve parsing performance in various cases ([#89](https://github.com/bpmn-io/moddle-xml/pull/89))
* `DEPS`: update to `saxen@12.1.3`

## 13.0.0

* `FEAT`: return export `warnings` from `Writer#toXML` and attach them to export errors ([#83](https://github.com/bpmn-io/moddle-xml/issues/83))
* `FEAT`: report generic attribute with unknown namespace prefix as export warning instead of `console.warn` ([#83](https://github.com/bpmn-io/moddle-xml/issues/83))

### Breaking Changes

* `Writer#toXML` returns `{ xml, warnings }` instead of the XML string. Use `const { xml } = writer.toXML(element)` to migrate.

## 12.3.2

* `FIX`: escape namespace URIs and reference IDs on export ([`GHSA-7f6h-27xg-f2fh`](https://github.com/bpmn-io/moddle-xml/security/advisories/GHSA-7f6h-27xg-f2fh))
* `FIX`: track element IDs in prototype-less map ([`GHSA-7f6h-27xg-f2fh`](https://github.com/bpmn-io/moddle-xml/security/advisories/GHSA-7f6h-27xg-f2fh))

## 12.3.1

* `FIX`: resolve used namespace once when logging usage ([#82](https://github.com/bpmn-io/moddle-xml/pull/82))

## 12.3.0

* `FEAT`: parse documents with deeply nested namespace declarations linearily ([nikku/saxen#33](https://github.com/nikku/saxen/pull/33))
* `DEPS`: update to `saxen@11.2.0`

## 12.2.0

* `FEAT`: serialize deeply nested documents in a scalable, stack-safe manner ([#81](https://github.com/bpmn-io/moddle-xml/pull/81), [`GHSA-x3vc-q6mj-47vp`](https://github.com/bpmn-io/moddle-xml/security/advisories/GHSA-x3vc-q6mj-47vp))

## 12.1.0

* `DEPS`: update to `saxen@11.1.0`
* `DEPS`: update to `min-dash@5.1.0`

## 12.0.0

* `CHORE`: drop CJS distribution, turn into ESM only module
* `DEPS`: update to `saxen@11.0.2`
* `DEPS`: update to `min-dash@5.0.0`

### Breaking Changes

* Dropped CJS distribution; consume in `Node >= 20.12` from CommonJS

## 11.0.0

* `FEAT`: add package `exports` ([#73](https://github.com/bpmn-io/moddle-xml/pull/73))
* `FEAT`: access `:xmlns` as a global name ([#69](https://github.com/bpmn-io/moddle-xml/pull/69), [`bdb5824`](https://github.com/bpmn-io/moddle-xml/pull/69/commits/bdb5824d8fc7727c20de40f5460f0f2b32b0d0c1))
* `FEAT`: allow to configure custom namespace map ([#69](https://github.com/bpmn-io/moddle-xml/pull/69), [`17d8cb0`](https://github.com/bpmn-io/moddle-xml/pull/69/commits/17d8cb0a737551c738b77c7e42bb7f3b56ab2fdb))
* `FEAT`: support alternative serialization methods ([#69](https://github.com/bpmn-io/moddle-xml/pull/69), [`2cb16b2`](https://github.com/bpmn-io/moddle-xml/pull/69/commits/2cb16b277c710ff1d4a53acfa78e243de898d0a5))
* `FIX`: correct export of generic element ([#69](https://github.com/bpmn-io/moddle-xml/pull/69), [`235504f`](https://github.com/bpmn-io/moddle-xml/pull/69/commits/235504f98488fced305e13a5b8a7e9f157f80232))
* `FIX`: remove broken `main` configuration ([#73](https://github.com/bpmn-io/moddle-xml/pull/73))
* `CHORE`: drop `UMD` distribution ([#73](https://github.com/bpmn-io/moddle-xml/pull/73))
* `DEPS`: update to `min-dash@4.2.1`
* `DEPS`: update to `min-dash@4.2.1`
* `DEPS`: update to `saxen@10`
* `DEPS`: update to `moddle@7`

### Breaking Changes

* UMD distribution no longer bundled. The module is now available as an ES module.

## 10.1.0

* `FEAT`: generate sourcemaps

## 10.0.0

* `DEPS`: update to `min-dash@4`
* `DEPS`: update to `moddle@6`
* `CHORE`: turn into ES module

## 9.0.6

* `FIX`: correctly handle duplicated attributes ([#66](https://github.com/bpmn-io/moddle-xml/issues/66))

## 9.0.5

* `FIX`: correct serialization of `xml` namespace attributes on `Any` elements ([#60](https://github.com/bpmn-io/moddle-xml/issues/60))
* `FIX`: do not trim non-empty element text ([#58](https://github.com/bpmn-io/moddle-xml/issues/58))

## 9.0.4

* `FIX`: make hasOwnProperty check safe ([#54](https://github.com/bpmn-io/moddle-xml/pull/54))

## 9.0.3

* `FIX`: handle default `xml` namespace ([#50](https://github.com/bpmn-io/moddle-xml/issues/50))

## 8.0.8

* `FIX`: handle default `xml` namespace

## 9.0.2

* `FIX`: recursively log namespace as used ([#49](https://github.com/bpmn-io/moddle-xml/pull/49))

## 8.0.7

* `FIX`: recursively log namespace as used ([#49](https://github.com/bpmn-io/moddle-xml/pull/49))

## 9.0.1

* `FIX`: correctly serialize nested local namespaced elements ([#47](https://github.com/bpmn-io/moddle-xml/pull/47))

## 8.0.6

* `FIX`: correctly serialize nested local namespaced elements ([#48](https://github.com/bpmn-io/moddle-xml/pull/48))

## 9.0.0

* `FEAT`: promisify `Reader#fromXML` ([#45](https://github.com/bpmn-io/moddle-xml/pull/45))

### Breaking Changes

* `Reader#fromXML` API now returns a Promise. Support for callbacks is dropped. Refer to the [documentation](https://github.com/bpmn-io/moddle-xml#read-xml) for updated usage information.

## 8.0.5

_Republish of `v8.0.4`._

## 8.0.4

* `CHORE`: bump to `saxen@8.1.2`

## 8.0.3

* `CHORE`: bump to `saxen@8.1.1`

## 8.0.2

* `FIX`: read element as type if conflicting named propery is defines an attribute ([#43](https://github.com/bpmn-io/moddle-xml/issues/43))

## 8.0.1

* `DOCS`: update documentation

## 8.0.0

* `FEAT`: provide pre-packaged distribution
* `CHORE`: bump to `moddle@5`

## 7.5.0

* `FEAT`: validate ID attributes are [QNames](http://www.w3.org/TR/REC-xml/#NT-NameChar)

## 7.4.1

* `FIX`: make ES5 compliant

## 7.4.0

* `CHORE`: get rid of `tiny-stack` as a dependency ([#38](https://github.com/bpmn-io/moddle-xml/pull/38))

## 7.3.0

* `FEAT`: warn on unexpected body text
* `FEAT`: warn on text outside root node
* `CHORE`: remove `console.log` during import ([#28](https://github.com/bpmn-io/moddle-xml/issues/28))
* `CHORE`: bump to [`saxen@8.1.0`](https://github.com/nikku/saxen/blob/master/CHANGELOG.md#810)

## 7.2.3

* `FIX`: correctly serialize extension attributes along with typed elements

## 7.2.0

* `FEAT`: warn on invalid attributes under well-known namespaces ([#32](https://github.com/bpmn-io/moddle-xml/issues/32))

## 7.1.0

* `CHORE`: bump dependency versions

## 7.0.0

### Breaking Changes

* `FEAT`: migrate to ES modules. Use `esm` or a ES module aware transpiler to consume this library.

## 6.0.0

* `FEAT`: encode entities in body properties (instead of escaping via `CDATA`) ([`5645b582`](https://github.com/bpmn-io/moddle-xml/commit/5645b5822644a461eba9f3da481362475f040984))

## 5.0.2

* `FIX`: properly handle `.` in attribute names

## 5.0.1

* `FIX`: decode entities in `text` nodes

## 5.0.0

* `FEAT`: replace lodash with [min-dash](https://github.com/bpmn-io/min-dash)
* `FEAT`: don't bail out from attribute parsing on parse errors  ([`fd0c8b40`](https://github.com/bpmn-io/moddle-xml/commit/fd0c8b4084b4d92565dd7d3099e283fbb98f1dd0))

## ...

Check `git log` for earlier history.
