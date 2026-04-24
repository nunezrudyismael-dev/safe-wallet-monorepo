# Review Learnings

Conventions distilled from recurring PR review feedback. Read before opening a PR (to pre-empt common feedback), and before reviewing one (to surface patterns faster).

This file is maintained semi-automatically by the `/safe-engineering:pr-learnings` skill, which periodically scans recent PR comments, extracts repeating patterns, and merges them into the rules below without duplicating what's already there.

**Scope note:** `AGENTS.md` holds non-negotiable hard rules (testing, workflow, feature architecture) that apply to every change. This file holds softer structural wisdom — patterns that emerged from actual reviews. Every rule here has been flagged at least once in a real PR; most have been flagged multiple times.

### Source PRs

Last analyzed 2026-04-24 · window since 2026-04-10 · PR range #7228–#7736 (152 PRs with review comments, 549 non-noise comments after filtering codescene/dependabot, every comment read end-to-end). Next run: resume with `updated:>=2026-04-24`.

---

### Feature architecture

- **Gate UI on both `$isReady` and `$isDisabled`.** `useLoadFeature` returns stub components while the feature is still loading, so `{!$isDisabled && <Section/>}` can render a half-populated section (e.g. an `<OR>` divider above buttons that still render `null`). Write `{!$isDisabled && $isReady && …}` whenever the section has multiple children that must appear together.
- **Keep `constants.ts` / `types.ts` / `enums` out of hook files.** A `useEmailLogin.ts` that also exports `OidcConnection` forces components to import from a hook to get the enum — mixes concerns and causes circular imports. Put shared symbols in `<feature>/constants.ts` or `<feature>/types.ts`.
- **Import directly from source within a feature.** Inside `src/features/foo/`, reach for `./hooks/useX` or `./utils/y` rather than the feature's own `index.ts` — importing through the index inside the feature causes circular dependencies via `createFeatureHandle`.
- **Match the feature folder convention exactly.** `features/<name>/components/<Component>/index.tsx`, not `features/<name>/<Component>/index.tsx`. Name a feature after the domain, not the component: `features/transactions`, not `features/pending-list`; `features/assets`, not `features/assets-list`. A sub-component of a feature is a folder under `components/`, never a sibling of the feature folder.
- **Move business logic out of render components into hooks.** Components should describe what to show, not compute it. If a component has `useMemo`/`useCallback` blocks deriving non-trivial state, extract them to a `hooks/useX.ts` in the same feature.
- **Replacing a wrapper component (`Header` → `Topbar`) requires listing every behavior it triggered.** Sidebar toggles, batch-open state, notification-renewal hooks, and similar side-effects silently disappear otherwise. Before merging a replacement, grep the old component's props and render tree, and confirm each is handled (or intentionally dropped with justification).
- **"Drop-in replacement" means reading every caller-supplied prop.** Don't hard-code what the previous component inherited from callers (`show`, variant colors, etc.) — honor the signature or change the export name.

### Auth & sessions

- **Don't mark the session authenticated from a client-side flag alone.** `sessionStorage.setItem('email_auth_pending', '1')` on redirect and `dispatch(setAuthenticated(...))` on return is not proof of successful OIDC login — the flag persists across aborted flows. Require a server-confirmed signal (e.g. a `/v1/auth/me` probe that returns 200) before dispatching `setAuthenticated`.
- **Sanitize redirect URLs before using them.** `window.location.href` as a default `redirect_url` carries over transient query params (especially `?error=...`) that the callback handler will then misinterpret. Default to pathname-only, and on the verification side enforce `https`, reject `username`/`password`, and reject non-default ports.

### Bundle size

- **Avoid `next/image` imports for static logos and decorative SVGs** — measured regressions of ~140KB to the main bundle. Use CSS background-image, CSS masks, or inline SVG.
- **Don't ship asset data URIs.** Base64 blobs in `apps/mobile/assets/wallet-icons/*.ts` inflate the bundle permanently. Host on `apps.safe.global` (or equivalent CDN) and reference by URL.
- **Motion + Tailwind transform classes collide.** Motion animates via inline `transform`, which overrides Tailwind classes like `-translate-x-1/2`. Put the centering on a parent element and the animation on the child.

### Testing: builders vs fixtures

- **Builders for unit tests, MSW fixtures for integration tests.** Unit tests use `Builder<T>` from `@/tests/Builder` (and `@/tests/builders/*` for shared shapes like `balances.ts`, `chains.ts`) because they let you isolate the exact field under test. Integration-style tests that exercise the network layer use the static CGW response snapshots in `config/test/msw/fixtures/`. Don't import fixture JSON into unit tests — fixtures are heavy and tied to specific Safes.
- **Always import `render` / `renderHook` from `@/tests/test-utils`**, never `@testing-library/react` directly — the wrapper injects providers that your component needs.
- **Assert the thing the test description claims.** "Verify total sum displays correctly" that only checks "some fiat value is visible" will pass while a sum regression slips through. Pair the description with the strongest assertion you can.
- **Prefer `data-testid` / keys over UI copy in assertions.** Only fall back to text matching when the test is specifically about rendering text.
- **Preserve existing `data-testid` attributes when refactoring.** The QA suite depends on them. Removing a `data-testid` from a component whose markup is otherwise unchanged will silently break E2E tests that look stable in your local run. If a refactor truly renames a component, grep cypress/\*\* for the old testid first.
- **For Cypress feature-flag toggling, use `main.injectChainFeature({...})`** from `apps/web/cypress/e2e/pages/main.page.js` rather than hand-rolling `cy.intercept('GET', '**/v2/chains**', ...)` per test.
- **Don't select by tag in Cypress.** `cy.contains('button', 'Save')` / `cy.contains('a', 'Get CLI')` are prohibited. Use `data-testid`, which the component props already expose.
- **Tests whose expectation depends on fixture data must assert the fixture has what the test needs.** `expect(result).toBe(expectedAddress)` where `expectedAddress` could be `undefined` if the deployments package drops a chain is a test that silently turns into a no-op. Add `expect(expectedAddress).toBeDefined()` before the real assertion.

### Redux / RTK Query

- **`dispatch(api.endpoints.X.initiate(...))` does not throw on HTTP errors** — it resolves with `{ data, error }`. Call `.unwrap()` (or check `result.error`) explicitly, or your `try/catch` is dead code and `setAuthenticated` / `setRemoved` / etc. will fire on failures too. This applies to every RTK Query mutation dispatch, not just list operations.
- **`isLoading` is the skeleton driver, not `isFetching`.** `isFetching` is true on every refetch, so gating UI on it flashes skeletons over already-loaded data. Use `isLoading` for first-load, `isFetching` for small refetch indicators.
- **RTK Query cache keys JSON-stringify their arguments.** For a query `getChainsConfigV2(CONFIG_SERVICE_KEY)` where the arg is a string, the persisted key is `` `getChainsConfigV2("MOBILE")` ``, not `` `getChainsConfigV2(MOBILE)` ``. Persistence filters that miss the quotes silently skip the entry.
- **Avoid duplicate selectors + derived state across parent and child.** If `Topbar` computes `unreadCount` from `selectNotifications` and its child `NotificationsPopover` does the same, lift the derivation once or expose it via ref — both subscriptions fire on every notification change.
- **Props read from `ref.current` during render don't update on ref mutation.** Refs don't trigger re-renders. If a child updates `ref.current.unreadCount` and the parent renders from it, the parent stays stale. Use state for values that must re-render the consumer.

### Mobile (Expo + Tamagui) — review patterns

- **Respect the bottom safe-area.** Device insets (iPhone home indicator, Android gesture nav) must be honored by footers and sheet bottoms. If a parent component (`BottomSheetFooter`) already offsets by `bottomInset`, don't also add `paddingBottom: insets.bottom` in the child — it double-applies.
- **Preserve element children through button/container refactors.** Wrapping `children` unconditionally in `Button.Text` breaks callers that pass `<ActivityIndicator>` or `<Loader>` as children. Keep non-string children outside the text node.
- **Clear Datadog / RUM user context when `activeSafe` becomes null.** `addUserExtraInfo({ safeAddress, chainId })` on change must be paired with a reset when the Safe disappears — otherwise subsequent events are mis-tagged.
- **Don't force `Appearance.setColorScheme` in auto theme mode.** Calling it with a resolved `'light'`/`'dark'` value when the user selected "auto" turns off the OS-follows-system behavior because `useColorScheme()` now reads the override you just set. Pass `null` for auto.
- **Check the actual return type of `refetch()` before awaiting it.** Some RTK Query / upstream hooks type `refetch` as synchronous `() => void`; `await refetch()` returns immediately and the pull-to-refresh indicator stops before data reloads. If you need "spinner until data back", wrap the underlying query, not the sync callback.
- **`minSdkVersion` vs `targetSdkVersion` in Expo config.** `minSdkVersion` is the compatibility floor — raising it drops older Android versions entirely. If the goal is "meet current Play requirements", change `targetSdkVersion` / `compileSdkVersion` instead. Only bump `minSdkVersion` with an explicit device-coverage decision.

### CI / Workflows

- **Tighten `pull_request_target` conditions.** Any job that runs on `pull_request_target` with `contents: write` / `actions: write` permissions must gate on same-repo forks: add `github.event.pull_request.head.repo.full_name == github.repository` to the `if:` guard. Especially when expanding conditions beyond `merged == true` (e.g. allowing closed-but-unmerged release branches).
- **`pull_request` triggers don't inherit secrets on fork PRs.** If the job needs `secrets.X`, don't run it on `pull_request` from forks — it will fail every time on external contributions. Gate with `github.event.pull_request.head.repo.full_name == github.repository`, or move the secret-dependent path to a separate job triggered by `pull_request_target` with careful guards.
- **`concurrency.group` needs the ref.** `group: ${{ github.workflow }}` alone causes `workflow_dispatch` on one branch to cancel the scheduled run on another. Use `${{ github.workflow }}-${{ github.ref }}` to scope per-branch, matching the existing repo convention.
- **`paths:` filters must include the workflow file itself.** A workflow that only runs on `apps/mobile/**` and `packages/**` will skip itself when you edit it — so you can't validate workflow changes in the PR that introduces them. Add the workflow path to its own filter.
- **Multiline secret values need heredoc delimiters in `$GITHUB_ENV`.** Writing `KEY=VALUE` lines breaks for values with newlines (JSON config strings). Use `KEY<<EOF / value / EOF` form. Consider a dynamic delimiter (e.g. `uuidgen`) if values could contain `EOF`.
- **The last line of a `run:` block becomes the step exit code.** `[ -n "$VAR" ] && echo ...` as the final line makes the step fail when `$VAR` is empty (because `[ -n "" ]` returns exit 1). Add `|| true` or restructure with `if`.
- **Don't hardcode matrix sizes inside the script.** Use `${{ strategy.job-total }}` for shard count, not a constant `SHARD_TOTAL=5`, or the sharding silently desyncs when someone adds a container.

### Code hygiene

- **One concern per PR.** If you notice an unrelated refactor while working on a feature, split it off. Drive-by changes hide behind the main diff and make reverts painful. Reviewers will ask "how did this slip in?" — save them the question.
- **Verify helper removal with `findReferences` before deleting.** A utility that looks unused may be called via a dynamic re-export or transitive path. Use the `LSP` tool's `findReferences` (or `grep -r`) before removing any exported symbol.
- **Don't leave `@deprecated` comments on files that callers still use.** Either migrate every caller in the same PR, or don't deprecate. Half-deprecated files confuse the next person and `@deprecated` becomes meaningless.
- **Export / import symmetry in data portability.** If you add a slice to `exportAppData`, add a matching parse in `useGlobalImportJsonParser`/`ImportDialog`. Otherwise users export, re-import, and silently lose data.
- **Validate before persisting, not after.** `dispatch(upsertX(...))` followed by `try { parseABI() } catch { setError(); return }` leaves the entry saved even when validation fails. Validate first.
- **Move static computations outside render.** `getAvatarColor(id)`, regex literals inside loops, and similar pure-of-props derivations should live at module scope, inside `useMemo`, or before the JSX — not re-computed on every render.
- **Clear provider/context state when its condition turns off.** `setContextSafeMessageHash(x)` inside `if (isEip712)` must have a matching reset in the `else` branch, or downstream consumers (threat analysis, safe-shield) see stale data.
- **Prefer named constants + `[...].includes(x)` over long `&&`-chained equality checks.** `!['unknown', 'invalid', 'known-other-chain', 'self-send'].includes(state)` reads better than four `!==` comparisons, and becomes self-documenting once the strings are hoisted to a `const` enum.
- **Use `sameAddress()` from `@safe-global/utils/utils/addresses`, never `.toLowerCase() === .toLowerCase()`.** Checksum-cased addresses compared with strict `===` (or `.includes()`) silently reject valid matches. `sameAddress` handles normalization once.
- **Safely look up dynamic dictionary keys.** Indexing a plain object with user-provided strings (`map[errorDescription]`) can resolve to `__proto__` / `toString`. Use `Object.hasOwn(map, key) ? map[key] : undefined`, or a `Map`, for anything whose key comes from URL params, messages, or JWT claims.
- **`router.query.x` can be `string[]` in Next.js.** A repeated query param produces an array. Check `typeof x === 'string'` before casting — don't force-cast to string, or arrays leak into downstream IDs (`Number([...]) === NaN`).
- **Normalize Safe version strings before deployment lookups.** Versions can carry metadata like `+L2` (e.g. `1.3.0+L2`). Strip it with `getCleanSafeVersion()` (or equivalent) before calling `safe-deployments` getters, or lookups return `undefined` for the chain.
- **Use semver comparators for version ranges, not `indexOf`.** `indexOf(unknown) === -1` silently returns the entire list. Use `semverSatisfies(candidate, '<=requested')` or explicit fallback.
- **Avoid scientific-notation strings in numeric inputs.** `value.toString()` produces `1e-7` for tiny values, which then fails every decimal-only parser downstream (`safeParseUnits`, `truncateToDecimals`). Format to fixed-point before storing.
- **Gate signing/proposing on loaded dependencies.** `decimals ?? 18` for a token that hasn't loaded yet encodes ERC-20 transfers at the wrong scale (USDC has 6). Block submit until the precondition is loaded, don't fall back.
- **Concurrent-submission guards must be synchronous (ref), not state.** `isSubmitting` from `useState` doesn't update between two rapid taps in the same tick — both pass the guard. Use `useRef(false)` inside the handler.
- **Don't cast `as T` when types don't line up.** `return 1 as number` and `something as T` on a union mismatch suppress the very safety net TS provides. Fix the types, don't paper over them.
- **Don't modify `apps/web/src/components/ui/*` directly.** These are shadcn primitives and will be overwritten by the next shadcn import. Customize via wrapper components, Tailwind config, or `cn()` overrides at call sites — never in the primitive file.
- **Move giant inline Tailwind strings to CSS modules.** `className="flex h-full min-h-0 w-full min-w-0 flex-col gap-2 overflow-y-auto overflow-x-hidden overscroll-contain [scrollbar-width:thin] [&::-webkit-scrollbar]:w-2 ..."` is unreadable. Extract to a `.module.css` class, keep only theme / layout utilities inline.
