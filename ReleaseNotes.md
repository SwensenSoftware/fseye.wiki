# Release Notes #

## v2.1.0, 6/14/14 ##

A new DataGridView-based plugin.

  * [Issue 30](../issues/30), Create and publish NuGet package for plugin authors to develop against
  * [Issue 43](../issues/43), Add DataGridView-based plugin

## v2.0.1, 9/10/13 ##

A couple high-priority bug fixes.

  * [Issue 39](../issues/39), Incorrect version of multiple top-level bindings of the same name from the same interactive submission is displayed
  * [Issue 40](../issues/40), Occasional "SplitterDistance must be between Panel1MinSize and Width - Panel2MinSize" exception kills FSI

## v2.0.0, 12/9/12 ##

Final non-beta release of v2.0.0, which includes the new plugin system as well as new support for Mono.

  * [Issue 37](../issues/37), Add support for Mono

## v2.0.0 beta 4, 8/9/12 ##

Critical bug fix for issue affecting both plugin authors and users.

  * [Issue 36](../issues/36), FsEye Plugin Loading Error when loading plugins marked as from "unsafe" internet location (affects included plugins)

## v2.0.0 beta 3, 7/31/12 ##

This release includes fixes and enhancements affecting plugin authors.

  * [Issue 34](../issues/34), Include FsEye.dll dir in plugin search
  * [Issue 35](../issues/35), Plugins fail to load if the plugin dir contains any non-dlls

## v2.0.0 beta 2, 7/23/12 ##

This release includes a high-priority fix affecting plugin authors.

  * [Issue 32](../issues/32), IWatchViewer.Watch signature needs to be changed slightly
  * [Issue 33](../issues/33), Improve plugin loading error message for ReflectionTypeLoadException

## v2.0.0 beta 1, 7/20/12 ##

This beta release primarily features work on a plugin system for FsEye. See the FsEye2Beta wiki page for documentation.

  * [Issue 25](../issues/25), Create plugin architecture and manager
  * [Issue 26](../issues/26), Create "View PropertyGrid" right-click context menu action
  * [Issue 27](../issues/27), Should not show "Copy Value" context menu item for organizational nodes such as "Non-public" and "Rest"

## v1.0.1, 4/13/12 ##

Maintenance release.

  * [Issue 19](../issues/19), Crashes when trying to see details of System.Windows.Forms.WebBrowser
  * [Issue 20](../issues/20), Bug: exception loading nodes for Ole object

## v1.0.0 final, 8/10/11 ##

  * [Issue 8](../issues/8), Implement Babel Icons
  * [Issue 9](../issues/9), Honor DebuggerBrowsable(DebuggerBrowsableState.Never)
  * [Issue 10](../issues/10), Remove Unquote dependency
  * [Issue 11](../issues/11), XML doc file missing
  * [Issue 12](../issues/12), Call Member nodes should only refresh the first time they are selected
  * [Issue 13](../issues/13), IEnumerator valued Watch.Children may only be enumerated once
  * [Issue 14](../issues/14), Performance slow when objects that require complex printing are submitted to FSI

## v1.0.0 beta 2, 6/02/11 ##

Feature enhancements and defect fixes.

  * [Issue 1](../issues/1), Defect: Should automatically reset Eye when the underlying WatchForm becomes disposed due to an exception
  * [Issue 2](../issues/2), Enhancement: Include method members in addition to field and property members as children of a watch
  * [Issue 3](../issues/3), Enhancement: Include fields, properties, and method from inherited base-class and explicit interfaces of a watch
  * [Issue 4](../issues/4), Enhancement: Upon loading, watches should display and load child watches for true value type when not null
  * [Issue 5](../issues/5), Enhancement: Add right-click context menu Copy Value function for loaded watches
  * [Issue 6](../issues/6), Enhancement: Add right-click context menu Refresh function for root watches
  * [Issue 7](../issues/7), Enhancement: Add right-click context menu Remove function for root watches and archives

## v1.0.0 beta 1, 5/07/11 ##

Initial release