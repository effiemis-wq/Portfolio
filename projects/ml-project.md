[Project 5.html](https://github.com/user-attachments/files/35884414/Project.5.html)
<!DOCTYPE html>

<html lang="en">
<head><meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Project 5</title><script src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.1.10/require.min.js"></script>
<style type="text/css">
    pre { line-height: 125%; }
td.linenos .normal { color: inherit; background-color: transparent; padding-left: 5px; padding-right: 5px; }
span.linenos { color: inherit; background-color: transparent; padding-left: 5px; padding-right: 5px; }
td.linenos .special { color: #000000; background-color: #ffffc0; padding-left: 5px; padding-right: 5px; }
span.linenos.special { color: #000000; background-color: #ffffc0; padding-left: 5px; padding-right: 5px; }
.highlight .hll { background-color: var(--jp-cell-editor-active-background) }
.highlight { background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color) }
.highlight .c { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment */
.highlight .err { color: var(--jp-mirror-editor-error-color) } /* Error */
.highlight .k { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword */
.highlight .o { color: var(--jp-mirror-editor-operator-color); font-weight: bold } /* Operator */
.highlight .p { color: var(--jp-mirror-editor-punctuation-color) } /* Punctuation */
.highlight .ch { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Hashbang */
.highlight .cm { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Multiline */
.highlight .cp { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Preproc */
.highlight .cpf { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.PreprocFile */
.highlight .c1 { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Single */
.highlight .cs { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Special */
.highlight .kc { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Constant */
.highlight .kd { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Declaration */
.highlight .kn { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Namespace */
.highlight .kp { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Pseudo */
.highlight .kr { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Reserved */
.highlight .kt { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Type */
.highlight .m { color: var(--jp-mirror-editor-number-color) } /* Literal.Number */
.highlight .s { color: var(--jp-mirror-editor-string-color) } /* Literal.String */
.highlight .ow { color: var(--jp-mirror-editor-operator-color); font-weight: bold } /* Operator.Word */
.highlight .pm { color: var(--jp-mirror-editor-punctuation-color) } /* Punctuation.Marker */
.highlight .w { color: var(--jp-mirror-editor-variable-color) } /* Text.Whitespace */
.highlight .mb { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Bin */
.highlight .mf { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Float */
.highlight .mh { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Hex */
.highlight .mi { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Integer */
.highlight .mo { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Oct */
.highlight .sa { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Affix */
.highlight .sb { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Backtick */
.highlight .sc { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Char */
.highlight .dl { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Delimiter */
.highlight .sd { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Doc */
.highlight .s2 { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Double */
.highlight .se { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Escape */
.highlight .sh { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Heredoc */
.highlight .si { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Interpol */
.highlight .sx { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Other */
.highlight .sr { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Regex */
.highlight .s1 { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Single */
.highlight .ss { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Symbol */
.highlight .il { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Integer.Long */
  </style>
<style type="text/css">
/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*
 * Mozilla scrollbar styling
 */

/* use standard opaque scrollbars for most nodes */
[data-jp-theme-scrollbars='true'] {
  scrollbar-color: rgb(var(--jp-scrollbar-thumb-color))
    var(--jp-scrollbar-background-color);
}

/* for code nodes, use a transparent style of scrollbar. These selectors
 * will match lower in the tree, and so will override the above */
[data-jp-theme-scrollbars='true'] .CodeMirror-hscrollbar,
[data-jp-theme-scrollbars='true'] .CodeMirror-vscrollbar {
  scrollbar-color: rgba(var(--jp-scrollbar-thumb-color), 0.5) transparent;
}

/* tiny scrollbar */

.jp-scrollbar-tiny {
  scrollbar-color: rgba(var(--jp-scrollbar-thumb-color), 0.5) transparent;
  scrollbar-width: thin;
}

/* tiny scrollbar */

.jp-scrollbar-tiny::-webkit-scrollbar,
.jp-scrollbar-tiny::-webkit-scrollbar-corner {
  background-color: transparent;
  height: 4px;
  width: 4px;
}

.jp-scrollbar-tiny::-webkit-scrollbar-thumb {
  background: rgba(var(--jp-scrollbar-thumb-color), 0.5);
}

.jp-scrollbar-tiny::-webkit-scrollbar-track:horizontal {
  border-left: 0 solid transparent;
  border-right: 0 solid transparent;
}

.jp-scrollbar-tiny::-webkit-scrollbar-track:vertical {
  border-top: 0 solid transparent;
  border-bottom: 0 solid transparent;
}

/*
 * Lumino
 */

.lm-ScrollBar[data-orientation='horizontal'] {
  min-height: 16px;
  max-height: 16px;
  min-width: 45px;
  border-top: 1px solid #a0a0a0;
}

.lm-ScrollBar[data-orientation='vertical'] {
  min-width: 16px;
  max-width: 16px;
  min-height: 45px;
  border-left: 1px solid #a0a0a0;
}

.lm-ScrollBar-button {
  background-color: #f0f0f0;
  background-position: center center;
  min-height: 15px;
  max-height: 15px;
  min-width: 15px;
  max-width: 15px;
}

.lm-ScrollBar-button:hover {
  background-color: #dadada;
}

.lm-ScrollBar-button.lm-mod-active {
  background-color: #cdcdcd;
}

.lm-ScrollBar-track {
  background: #f0f0f0;
}

.lm-ScrollBar-thumb {
  background: #cdcdcd;
}

.lm-ScrollBar-thumb:hover {
  background: #bababa;
}

.lm-ScrollBar-thumb.lm-mod-active {
  background: #a0a0a0;
}

.lm-ScrollBar[data-orientation='horizontal'] .lm-ScrollBar-thumb {
  height: 100%;
  min-width: 15px;
  border-left: 1px solid #a0a0a0;
  border-right: 1px solid #a0a0a0;
}

.lm-ScrollBar[data-orientation='vertical'] .lm-ScrollBar-thumb {
  width: 100%;
  min-height: 15px;
  border-top: 1px solid #a0a0a0;
  border-bottom: 1px solid #a0a0a0;
}

.lm-ScrollBar[data-orientation='horizontal']
  .lm-ScrollBar-button[data-action='decrement'] {
  background-image: var(--jp-icon-caret-left);
  background-size: 17px;
}

.lm-ScrollBar[data-orientation='horizontal']
  .lm-ScrollBar-button[data-action='increment'] {
  background-image: var(--jp-icon-caret-right);
  background-size: 17px;
}

.lm-ScrollBar[data-orientation='vertical']
  .lm-ScrollBar-button[data-action='decrement'] {
  background-image: var(--jp-icon-caret-up);
  background-size: 17px;
}

.lm-ScrollBar[data-orientation='vertical']
  .lm-ScrollBar-button[data-action='increment'] {
  background-image: var(--jp-icon-caret-down);
  background-size: 17px;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-Widget {
  box-sizing: border-box;
  position: relative;
  overflow: hidden;
}

.lm-Widget.lm-mod-hidden {
  display: none !important;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

.lm-AccordionPanel[data-orientation='horizontal'] > .lm-AccordionPanel-title {
  /* Title is rotated for horizontal accordion panel using CSS */
  display: block;
  transform-origin: top left;
  transform: rotate(-90deg) translate(-100%);
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-CommandPalette {
  display: flex;
  flex-direction: column;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

.lm-CommandPalette-search {
  flex: 0 0 auto;
}

.lm-CommandPalette-content {
  flex: 1 1 auto;
  margin: 0;
  padding: 0;
  min-height: 0;
  overflow: auto;
  list-style-type: none;
}

.lm-CommandPalette-header {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.lm-CommandPalette-item {
  display: flex;
  flex-direction: row;
}

.lm-CommandPalette-itemIcon {
  flex: 0 0 auto;
}

.lm-CommandPalette-itemContent {
  flex: 1 1 auto;
  overflow: hidden;
}

.lm-CommandPalette-itemShortcut {
  flex: 0 0 auto;
}

.lm-CommandPalette-itemLabel {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.lm-close-icon {
  border: 1px solid transparent;
  background-color: transparent;
  position: absolute;
  z-index: 1;
  right: 3%;
  top: 0;
  bottom: 0;
  margin: auto;
  padding: 7px 0;
  display: none;
  vertical-align: middle;
  outline: 0;
  cursor: pointer;
}
.lm-close-icon:after {
  content: 'X';
  display: block;
  width: 15px;
  height: 15px;
  text-align: center;
  color: #000;
  font-weight: normal;
  font-size: 12px;
  cursor: pointer;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-DockPanel {
  z-index: 0;
}

.lm-DockPanel-widget {
  z-index: 0;
}

.lm-DockPanel-tabBar {
  z-index: 1;
}

.lm-DockPanel-handle {
  z-index: 2;
}

.lm-DockPanel-handle.lm-mod-hidden {
  display: none !important;
}

.lm-DockPanel-handle:after {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  content: '';
}

.lm-DockPanel-handle[data-orientation='horizontal'] {
  cursor: ew-resize;
}

.lm-DockPanel-handle[data-orientation='vertical'] {
  cursor: ns-resize;
}

.lm-DockPanel-handle[data-orientation='horizontal']:after {
  left: 50%;
  min-width: 8px;
  transform: translateX(-50%);
}

.lm-DockPanel-handle[data-orientation='vertical']:after {
  top: 50%;
  min-height: 8px;
  transform: translateY(-50%);
}

.lm-DockPanel-overlay {
  z-index: 3;
  box-sizing: border-box;
  pointer-events: none;
}

.lm-DockPanel-overlay.lm-mod-hidden {
  display: none !important;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-Menu {
  z-index: 10000;
  position: absolute;
  white-space: nowrap;
  overflow-x: hidden;
  overflow-y: auto;
  outline: none;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

.lm-Menu-content {
  margin: 0;
  padding: 0;
  display: table;
  list-style-type: none;
}

.lm-Menu-item {
  display: table-row;
}

.lm-Menu-item.lm-mod-hidden,
.lm-Menu-item.lm-mod-collapsed {
  display: none !important;
}

.lm-Menu-itemIcon,
.lm-Menu-itemSubmenuIcon {
  display: table-cell;
  text-align: center;
}

.lm-Menu-itemLabel {
  display: table-cell;
  text-align: left;
}

.lm-Menu-itemShortcut {
  display: table-cell;
  text-align: right;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-MenuBar {
  outline: none;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

.lm-MenuBar-content {
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: row;
  list-style-type: none;
}

.lm-MenuBar-item {
  box-sizing: border-box;
}

.lm-MenuBar-itemIcon,
.lm-MenuBar-itemLabel {
  display: inline-block;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-ScrollBar {
  display: flex;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

.lm-ScrollBar[data-orientation='horizontal'] {
  flex-direction: row;
}

.lm-ScrollBar[data-orientation='vertical'] {
  flex-direction: column;
}

.lm-ScrollBar-button {
  box-sizing: border-box;
  flex: 0 0 auto;
}

.lm-ScrollBar-track {
  box-sizing: border-box;
  position: relative;
  overflow: hidden;
  flex: 1 1 auto;
}

.lm-ScrollBar-thumb {
  box-sizing: border-box;
  position: absolute;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-SplitPanel-child {
  z-index: 0;
}

.lm-SplitPanel-handle {
  z-index: 1;
}

.lm-SplitPanel-handle.lm-mod-hidden {
  display: none !important;
}

.lm-SplitPanel-handle:after {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  content: '';
}

.lm-SplitPanel[data-orientation='horizontal'] > .lm-SplitPanel-handle {
  cursor: ew-resize;
}

.lm-SplitPanel[data-orientation='vertical'] > .lm-SplitPanel-handle {
  cursor: ns-resize;
}

.lm-SplitPanel[data-orientation='horizontal'] > .lm-SplitPanel-handle:after {
  left: 50%;
  min-width: 8px;
  transform: translateX(-50%);
}

.lm-SplitPanel[data-orientation='vertical'] > .lm-SplitPanel-handle:after {
  top: 50%;
  min-height: 8px;
  transform: translateY(-50%);
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-TabBar {
  display: flex;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

.lm-TabBar[data-orientation='horizontal'] {
  flex-direction: row;
  align-items: flex-end;
}

.lm-TabBar[data-orientation='vertical'] {
  flex-direction: column;
  align-items: flex-end;
}

.lm-TabBar-content {
  margin: 0;
  padding: 0;
  display: flex;
  flex: 1 1 auto;
  list-style-type: none;
}

.lm-TabBar[data-orientation='horizontal'] > .lm-TabBar-content {
  flex-direction: row;
}

.lm-TabBar[data-orientation='vertical'] > .lm-TabBar-content {
  flex-direction: column;
}

.lm-TabBar-tab {
  display: flex;
  flex-direction: row;
  box-sizing: border-box;
  overflow: hidden;
  touch-action: none; /* Disable native Drag/Drop */
}

.lm-TabBar-tabIcon,
.lm-TabBar-tabCloseIcon {
  flex: 0 0 auto;
}

.lm-TabBar-tabLabel {
  flex: 1 1 auto;
  overflow: hidden;
  white-space: nowrap;
}

.lm-TabBar-tabInput {
  user-select: all;
  width: 100%;
  box-sizing: border-box;
}

.lm-TabBar-tab.lm-mod-hidden {
  display: none !important;
}

.lm-TabBar-addButton.lm-mod-hidden {
  display: none !important;
}

.lm-TabBar.lm-mod-dragging .lm-TabBar-tab {
  position: relative;
}

.lm-TabBar.lm-mod-dragging[data-orientation='horizontal'] .lm-TabBar-tab {
  left: 0;
  transition: left 150ms ease;
}

.lm-TabBar.lm-mod-dragging[data-orientation='vertical'] .lm-TabBar-tab {
  top: 0;
  transition: top 150ms ease;
}

.lm-TabBar.lm-mod-dragging .lm-TabBar-tab.lm-mod-dragging {
  transition: none;
}

.lm-TabBar-tabLabel .lm-TabBar-tabInput {
  user-select: all;
  width: 100%;
  box-sizing: border-box;
  background: inherit;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-TabPanel-tabBar {
  z-index: 1;
}

.lm-TabPanel-stackedPanel {
  z-index: 0;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-Collapse {
  display: flex;
  flex-direction: column;
  align-items: stretch;
}

.jp-Collapse-header {
  padding: 1px 12px;
  background-color: var(--jp-layout-color1);
  border-bottom: solid var(--jp-border-width) var(--jp-border-color2);
  color: var(--jp-ui-font-color1);
  cursor: pointer;
  display: flex;
  align-items: center;
  font-size: var(--jp-ui-font-size0);
  font-weight: 600;
  text-transform: uppercase;
  user-select: none;
}

.jp-Collapser-icon {
  height: 16px;
}

.jp-Collapse-header-collapsed .jp-Collapser-icon {
  transform: rotate(-90deg);
  margin: auto 0;
}

.jp-Collapser-title {
  line-height: 25px;
}

.jp-Collapse-contents {
  padding: 0 12px;
  background-color: var(--jp-layout-color1);
  color: var(--jp-ui-font-color1);
  overflow: auto;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/* This file was auto-generated by ensureUiComponents() in @jupyterlab/buildutils */

/**
 * (DEPRECATED) Support for consuming icons as CSS background images
 */

/* Icons urls */

:root {
  --jp-icon-add-above: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTQiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxNCAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPGcgY2xpcC1wYXRoPSJ1cmwoI2NsaXAwXzEzN18xOTQ5MikiPgo8cGF0aCBjbGFzcz0ianAtaWNvbjMiIGQ9Ik00Ljc1IDQuOTMwNjZINi42MjVWNi44MDU2NkM2LjYyNSA3LjAxMTkxIDYuNzkzNzUgNy4xODA2NiA3IDcuMTgwNjZDNy4yMDYyNSA3LjE4MDY2IDcuMzc1IDcuMDExOTEgNy4zNzUgNi44MDU2NlY0LjkzMDY2SDkuMjVDOS40NTYyNSA0LjkzMDY2IDkuNjI1IDQuNzYxOTEgOS42MjUgNC41NTU2NkM5LjYyNSA0LjM0OTQxIDkuNDU2MjUgNC4xODA2NiA5LjI1IDQuMTgwNjZINy4zNzVWMi4zMDU2NkM3LjM3NSAyLjA5OTQxIDcuMjA2MjUgMS45MzA2NiA3IDEuOTMwNjZDNi43OTM3NSAxLjkzMDY2IDYuNjI1IDIuMDk5NDEgNi42MjUgMi4zMDU2NlY0LjE4MDY2SDQuNzVDNC41NDM3NSA0LjE4MDY2IDQuMzc1IDQuMzQ5NDEgNC4zNzUgNC41NTU2NkM0LjM3NSA0Ljc2MTkxIDQuNTQzNzUgNC45MzA2NiA0Ljc1IDQuOTMwNjZaIiBmaWxsPSIjNjE2MTYxIiBzdHJva2U9IiM2MTYxNjEiIHN0cm9rZS13aWR0aD0iMC43Ii8+CjwvZz4KPHBhdGggY2xhc3M9ImpwLWljb24zIiBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGNsaXAtcnVsZT0iZXZlbm9kZCIgZD0iTTExLjUgOS41VjExLjVMMi41IDExLjVWOS41TDExLjUgOS41Wk0xMiA4QzEyLjU1MjMgOCAxMyA4LjQ0NzcyIDEzIDlWMTJDMTMgMTIuNTUyMyAxMi41NTIzIDEzIDEyIDEzTDIgMTNDMS40NDc3MiAxMyAxIDEyLjU1MjMgMSAxMlY5QzEgOC40NDc3MiAxLjQ0NzcxIDggMiA4TDEyIDhaIiBmaWxsPSIjNjE2MTYxIi8+CjxkZWZzPgo8Y2xpcFBhdGggaWQ9ImNsaXAwXzEzN18xOTQ5MiI+CjxyZWN0IGNsYXNzPSJqcC1pY29uMyIgd2lkdGg9IjYiIGhlaWdodD0iNiIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0ibWF0cml4KC0xIDAgMCAxIDEwIDEuNTU1NjYpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==);
  --jp-icon-add-below: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTQiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxNCAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPGcgY2xpcC1wYXRoPSJ1cmwoI2NsaXAwXzEzN18xOTQ5OCkiPgo8cGF0aCBjbGFzcz0ianAtaWNvbjMiIGQ9Ik05LjI1IDEwLjA2OTNMNy4zNzUgMTAuMDY5M0w3LjM3NSA4LjE5NDM0QzcuMzc1IDcuOTg4MDkgNy4yMDYyNSA3LjgxOTM0IDcgNy44MTkzNEM2Ljc5Mzc1IDcuODE5MzQgNi42MjUgNy45ODgwOSA2LjYyNSA4LjE5NDM0TDYuNjI1IDEwLjA2OTNMNC43NSAxMC4wNjkzQzQuNTQzNzUgMTAuMDY5MyA0LjM3NSAxMC4yMzgxIDQuMzc1IDEwLjQ0NDNDNC4zNzUgMTAuNjUwNiA0LjU0Mzc1IDEwLjgxOTMgNC43NSAxMC44MTkzTDYuNjI1IDEwLjgxOTNMNi42MjUgMTIuNjk0M0M2LjYyNSAxMi45MDA2IDYuNzkzNzUgMTMuMDY5MyA3IDEzLjA2OTNDNy4yMDYyNSAxMy4wNjkzIDcuMzc1IDEyLjkwMDYgNy4zNzUgMTIuNjk0M0w3LjM3NSAxMC44MTkzTDkuMjUgMTAuODE5M0M5LjQ1NjI1IDEwLjgxOTMgOS42MjUgMTAuNjUwNiA5LjYyNSAxMC40NDQzQzkuNjI1IDEwLjIzODEgOS40NTYyNSAxMC4wNjkzIDkuMjUgMTAuMDY5M1oiIGZpbGw9IiM2MTYxNjEiIHN0cm9rZT0iIzYxNjE2MSIgc3Ryb2tlLXdpZHRoPSIwLjciLz4KPC9nPgo8cGF0aCBjbGFzcz0ianAtaWNvbjMiIGZpbGwtcnVsZT0iZXZlbm9kZCIgY2xpcC1ydWxlPSJldmVub2RkIiBkPSJNMi41IDUuNUwyLjUgMy41TDExLjUgMy41TDExLjUgNS41TDIuNSA1LjVaTTIgN0MxLjQ0NzcyIDcgMSA2LjU1MjI4IDEgNkwxIDNDMSAyLjQ0NzcyIDEuNDQ3NzIgMiAyIDJMMTIgMkMxMi41NTIzIDIgMTMgMi40NDc3MiAxMyAzTDEzIDZDMTMgNi41NTIyOSAxMi41NTIzIDcgMTIgN0wyIDdaIiBmaWxsPSIjNjE2MTYxIi8+CjxkZWZzPgo8Y2xpcFBhdGggaWQ9ImNsaXAwXzEzN18xOTQ5OCI+CjxyZWN0IGNsYXNzPSJqcC1pY29uMyIgd2lkdGg9IjYiIGhlaWdodD0iNiIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0ibWF0cml4KDEgMS43NDg0NmUtMDcgMS43NDg0NmUtMDcgLTEgNCAxMy40NDQzKSIvPgo8L2NsaXBQYXRoPgo8L2RlZnM+Cjwvc3ZnPgo=);
  --jp-icon-add: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTE5IDEzaC02djZoLTJ2LTZINXYtMmg2VjVoMnY2aDZ2MnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-bell: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE2IDE2IiB2ZXJzaW9uPSIxLjEiPgogICA8cGF0aCBjbGFzcz0ianAtaWNvbjIganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjMzMzMzMzIgogICAgICBkPSJtOCAwLjI5Yy0xLjQgMC0yLjcgMC43My0zLjYgMS44LTEuMiAxLjUtMS40IDMuNC0xLjUgNS4yLTAuMTggMi4yLTAuNDQgNC0yLjMgNS4zbDAuMjggMS4zaDVjMC4wMjYgMC42NiAwLjMyIDEuMSAwLjcxIDEuNSAwLjg0IDAuNjEgMiAwLjYxIDIuOCAwIDAuNTItMC40IDAuNi0xIDAuNzEtMS41aDVsMC4yOC0xLjNjLTEuOS0wLjk3LTIuMi0zLjMtMi4zLTUuMy0wLjEzLTEuOC0wLjI2LTMuNy0xLjUtNS4yLTAuODUtMS0yLjItMS44LTMuNi0xLjh6bTAgMS40YzAuODggMCAxLjkgMC41NSAyLjUgMS4zIDAuODggMS4xIDEuMSAyLjcgMS4yIDQuNCAwLjEzIDEuNyAwLjIzIDMuNiAxLjMgNS4yaC0xMGMxLjEtMS42IDEuMi0zLjQgMS4zLTUuMiAwLjEzLTEuNyAwLjMtMy4zIDEuMi00LjQgMC41OS0wLjcyIDEuNi0xLjMgMi41LTEuM3ptLTAuNzQgMTJoMS41Yy0wLjAwMTUgMC4yOCAwLjAxNSAwLjc5LTAuNzQgMC43OS0wLjczIDAuMDAxNi0wLjcyLTAuNTMtMC43NC0wLjc5eiIgLz4KPC9zdmc+Cg==);
  --jp-icon-bug-dot: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiM2MTYxNjEiPgogICAgICAgIDxwYXRoIGZpbGwtcnVsZT0iZXZlbm9kZCIgY2xpcC1ydWxlPSJldmVub2RkIiBkPSJNMTcuMTkgOEgyMFYxMEgxNy45MUMxNy45NiAxMC4zMyAxOCAxMC42NiAxOCAxMVYxMkgyMFYxNEgxOC41SDE4VjE0LjAyNzVDMTUuNzUgMTQuMjc2MiAxNCAxNi4xODM3IDE0IDE4LjVDMTQgMTkuMjA4IDE0LjE2MzUgMTkuODc3OSAxNC40NTQ5IDIwLjQ3MzlDMTMuNzA2MyAyMC44MTE3IDEyLjg3NTcgMjEgMTIgMjFDOS43OCAyMSA3Ljg1IDE5Ljc5IDYuODEgMThINFYxNkg2LjA5QzYuMDQgMTUuNjcgNiAxNS4zNCA2IDE1VjE0SDRWMTJINlYxMUM2IDEwLjY2IDYuMDQgMTAuMzMgNi4wOSAxMEg0VjhINi44MUM3LjI2IDcuMjIgNy44OCA2LjU1IDguNjIgNi4wNEw3IDQuNDFMOC40MSAzTDEwLjU5IDUuMTdDMTEuMDQgNS4wNiAxMS41MSA1IDEyIDVDMTIuNDkgNSAxMi45NiA1LjA2IDEzLjQyIDUuMTdMMTUuNTkgM0wxNyA0LjQxTDE1LjM3IDYuMDRDMTYuMTIgNi41NSAxNi43NCA3LjIyIDE3LjE5IDhaTTEwIDE2SDE0VjE0SDEwVjE2Wk0xMCAxMkgxNFYxMEgxMFYxMloiIGZpbGw9IiM2MTYxNjEiLz4KICAgICAgICA8cGF0aCBkPSJNMjIgMTguNUMyMiAyMC40MzMgMjAuNDMzIDIyIDE4LjUgMjJDMTYuNTY3IDIyIDE1IDIwLjQzMyAxNSAxOC41QzE1IDE2LjU2NyAxNi41NjcgMTUgMTguNSAxNUMyMC40MzMgMTUgMjIgMTYuNTY3IDIyIDE4LjVaIiBmaWxsPSIjNjE2MTYxIi8+CiAgICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-bug: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxwYXRoIGQ9Ik0yMCA4aC0yLjgxYy0uNDUtLjc4LTEuMDctMS40NS0xLjgyLTEuOTZMMTcgNC40MSAxNS41OSAzbC0yLjE3IDIuMTdDMTIuOTYgNS4wNiAxMi40OSA1IDEyIDVjLS40OSAwLS45Ni4wNi0xLjQxLjE3TDguNDEgMyA3IDQuNDFsMS42MiAxLjYzQzcuODggNi41NSA3LjI2IDcuMjIgNi44MSA4SDR2MmgyLjA5Yy0uMDUuMzMtLjA5LjY2LS4wOSAxdjFINHYyaDJ2MWMwIC4zNC4wNC42Ny4wOSAxSDR2MmgyLjgxYzEuMDQgMS43OSAyLjk3IDMgNS4xOSAzczQuMTUtMS4yMSA1LjE5LTNIMjB2LTJoLTIuMDljLjA1LS4zMy4wOS0uNjYuMDktMXYtMWgydi0yaC0ydi0xYzAtLjM0LS4wNC0uNjctLjA5LTFIMjBWOHptLTYgOGgtNHYtMmg0djJ6bTAtNGgtNHYtMmg0djJ6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-build: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTE0LjkgMTcuNDVDMTYuMjUgMTcuNDUgMTcuMzUgMTYuMzUgMTcuMzUgMTVDMTcuMzUgMTMuNjUgMTYuMjUgMTIuNTUgMTQuOSAxMi41NUMxMy41NCAxMi41NSAxMi40NSAxMy42NSAxMi40NSAxNUMxMi40NSAxNi4zNSAxMy41NCAxNy40NSAxNC45IDE3LjQ1Wk0yMC4xIDE1LjY4TDIxLjU4IDE2Ljg0QzIxLjcxIDE2Ljk1IDIxLjc1IDE3LjEzIDIxLjY2IDE3LjI5TDIwLjI2IDE5LjcxQzIwLjE3IDE5Ljg2IDIwIDE5LjkyIDE5LjgzIDE5Ljg2TDE4LjA5IDE5LjE2QzE3LjczIDE5LjQ0IDE3LjMzIDE5LjY3IDE2LjkxIDE5Ljg1TDE2LjY0IDIxLjdDMTYuNjIgMjEuODcgMTYuNDcgMjIgMTYuMyAyMkgxMy41QzEzLjMyIDIyIDEzLjE4IDIxLjg3IDEzLjE1IDIxLjdMMTIuODkgMTkuODVDMTIuNDYgMTkuNjcgMTIuMDcgMTkuNDQgMTEuNzEgMTkuMTZMOS45NjAwMiAxOS44NkM5LjgxMDAyIDE5LjkyIDkuNjIwMDIgMTkuODYgOS41NDAwMiAxOS43MUw4LjE0MDAyIDE3LjI5QzguMDUwMDIgMTcuMTMgOC4wOTAwMiAxNi45NSA4LjIyMDAyIDE2Ljg0TDkuNzAwMDIgMTUuNjhMOS42NTAwMSAxNUw5LjcwMDAyIDE0LjMxTDguMjIwMDIgMTMuMTZDOC4wOTAwMiAxMy4wNSA4LjA1MDAyIDEyLjg2IDguMTQwMDIgMTIuNzFMOS41NDAwMiAxMC4yOUM5LjYyMDAyIDEwLjEzIDkuODEwMDIgMTAuMDcgOS45NjAwMiAxMC4xM0wxMS43MSAxMC44NEMxMi4wNyAxMC41NiAxMi40NiAxMC4zMiAxMi44OSAxMC4xNUwxMy4xNSA4LjI4OTk4QzEzLjE4IDguMTI5OTggMTMuMzIgNy45OTk5OCAxMy41IDcuOTk5OThIMTYuM0MxNi40NyA3Ljk5OTk4IDE2LjYyIDguMTI5OTggMTYuNjQgOC4yODk5OEwxNi45MSAxMC4xNUMxNy4zMyAxMC4zMiAxNy43MyAxMC41NiAxOC4wOSAxMC44NEwxOS44MyAxMC4xM0MyMCAxMC4wNyAyMC4xNyAxMC4xMyAyMC4yNiAxMC4yOUwyMS42NiAxMi43MUMyMS43NSAxMi44NiAyMS43MSAxMy4wNSAyMS41OCAxMy4xNkwyMC4xIDE0LjMxTDIwLjE1IDE1TDIwLjEgMTUuNjhaIi8+CiAgICA8cGF0aCBkPSJNNy4zMjk2NiA3LjQ0NDU0QzguMDgzMSA3LjAwOTU0IDguMzM5MzIgNi4wNTMzMiA3LjkwNDMyIDUuMjk5ODhDNy40NjkzMiA0LjU0NjQzIDYuNTA4MSA0LjI4MTU2IDUuNzU0NjYgNC43MTY1NkM1LjM5MTc2IDQuOTI2MDggNS4xMjY5NSA1LjI3MTE4IDUuMDE4NDkgNS42NzU5NEM0LjkxMDA0IDYuMDgwNzEgNC45NjY4MiA2LjUxMTk4IDUuMTc2MzQgNi44NzQ4OEM1LjYxMTM0IDcuNjI4MzIgNi41NzYyMiA3Ljg3OTU0IDcuMzI5NjYgNy40NDQ1NFpNOS42NTcxOCA0Ljc5NTkzTDEwLjg2NzIgNC45NTE3OUMxMC45NjI4IDQuOTc3NDEgMTEuMDQwMiA1LjA3MTMzIDExLjAzODIgNS4xODc5M0wxMS4wMzg4IDYuOTg4OTNDMTEuMDQ1NSA3LjEwMDU0IDEwLjk2MTYgNy4xOTUxOCAxMC44NTUgNy4yMTA1NEw5LjY2MDAxIDcuMzgwODNMOS4yMzkxNSA4LjEzMTg4TDkuNjY5NjEgOS4yNTc0NUM5LjcwNzI5IDkuMzYyNzEgOS42NjkzNCA5LjQ3Njk5IDkuNTc0MDggOS41MzE5OUw4LjAxNTIzIDEwLjQzMkM3LjkxMTMxIDEwLjQ5MiA3Ljc5MzM3IDEwLjQ2NzcgNy43MjEwNSAxMC4zODI0TDYuOTg3NDggOS40MzE4OEw2LjEwOTMxIDkuNDMwODNMNS4zNDcwNCAxMC4zOTA1QzUuMjg5MDkgMTAuNDcwMiA1LjE3MzgzIDEwLjQ5MDUgNS4wNzE4NyAxMC40MzM5TDMuNTEyNDUgOS41MzI5M0MzLjQxMDQ5IDkuNDc2MzMgMy4zNzY0NyA5LjM1NzQxIDMuNDEwNzUgOS4yNTY3OUwzLjg2MzQ3IDguMTQwOTNMMy42MTc0OSA3Ljc3NDg4TDMuNDIzNDcgNy4zNzg4M0wyLjIzMDc1IDcuMjEyOTdDMi4xMjY0NyA3LjE5MjM1IDIuMDQwNDkgNy4xMDM0MiAyLjA0MjQ1IDYuOTg2ODJMMi4wNDE4NyA1LjE4NTgyQzIuMDQzODMgNS4wNjkyMiAyLjExOTA5IDQuOTc5NTggMi4yMTcwNCA0Ljk2OTIyTDMuNDIwNjUgNC43OTM5M0wzLjg2NzQ5IDQuMDI3ODhMMy40MTEwNSAyLjkxNzMxQzMuMzczMzcgMi44MTIwNCAzLjQxMTMxIDIuNjk3NzYgMy41MTUyMyAyLjYzNzc2TDUuMDc0MDggMS43Mzc3NkM1LjE2OTM0IDEuNjgyNzYgNS4yODcyOSAxLjcwNzA0IDUuMzU5NjEgMS43OTIzMUw2LjExOTE1IDIuNzI3ODhMNi45ODAwMSAyLjczODkzTDcuNzI0OTYgMS43ODkyMkM3Ljc5MTU2IDEuNzA0NTggNy45MTU0OCAxLjY3OTIyIDguMDA4NzkgMS43NDA4Mkw5LjU2ODIxIDIuNjQxODJDOS42NzAxNyAyLjY5ODQyIDkuNzEyODUgMi44MTIzNCA5LjY4NzIzIDIuOTA3OTdMOS4yMTcxOCA0LjAzMzgzTDkuNDYzMTYgNC4zOTk4OEw5LjY1NzE4IDQuNzk1OTNaIi8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-caret-down-empty-thin: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwIDIwIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSIgc2hhcGUtcmVuZGVyaW5nPSJnZW9tZXRyaWNQcmVjaXNpb24iPgoJCTxwb2x5Z29uIGNsYXNzPSJzdDEiIHBvaW50cz0iOS45LDEzLjYgMy42LDcuNCA0LjQsNi42IDkuOSwxMi4yIDE1LjQsNi43IDE2LjEsNy40ICIvPgoJPC9nPgo8L3N2Zz4K);
  --jp-icon-caret-down-empty: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiIHNoYXBlLXJlbmRlcmluZz0iZ2VvbWV0cmljUHJlY2lzaW9uIj4KICAgIDxwYXRoIGQ9Ik01LjIsNS45TDksOS43bDMuOC0zLjhsMS4yLDEuMmwtNC45LDVsLTQuOS01TDUuMiw1Ljl6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-caret-down: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiIHNoYXBlLXJlbmRlcmluZz0iZ2VvbWV0cmljUHJlY2lzaW9uIj4KICAgIDxwYXRoIGQ9Ik01LjIsNy41TDksMTEuMmwzLjgtMy44SDUuMnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-caret-left: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSIgc2hhcGUtcmVuZGVyaW5nPSJnZW9tZXRyaWNQcmVjaXNpb24iPgoJCTxwYXRoIGQ9Ik0xMC44LDEyLjhMNy4xLDlsMy44LTMuOGwwLDcuNkgxMC44eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-caret-right: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiIHNoYXBlLXJlbmRlcmluZz0iZ2VvbWV0cmljUHJlY2lzaW9uIj4KICAgIDxwYXRoIGQ9Ik03LjIsNS4yTDEwLjksOWwtMy44LDMuOFY1LjJINy4yeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-caret-up-empty-thin: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwIDIwIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSIgc2hhcGUtcmVuZGVyaW5nPSJnZW9tZXRyaWNQcmVjaXNpb24iPgoJCTxwb2x5Z29uIGNsYXNzPSJzdDEiIHBvaW50cz0iMTUuNCwxMy4zIDkuOSw3LjcgNC40LDEzLjIgMy42LDEyLjUgOS45LDYuMyAxNi4xLDEyLjYgIi8+Cgk8L2c+Cjwvc3ZnPgo=);
  --jp-icon-caret-up: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSIgc2hhcGUtcmVuZGVyaW5nPSJnZW9tZXRyaWNQcmVjaXNpb24iPgoJCTxwYXRoIGQ9Ik01LjIsMTAuNUw5LDYuOGwzLjgsMy44SDUuMnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-case-sensitive: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwIDIwIj4KICA8ZyBjbGFzcz0ianAtaWNvbjIiIGZpbGw9IiM0MTQxNDEiPgogICAgPHJlY3QgeD0iMiIgeT0iMiIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2Ii8+CiAgPC9nPgogIDxnIGNsYXNzPSJqcC1pY29uLWFjY2VudDIiIGZpbGw9IiNGRkYiPgogICAgPHBhdGggZD0iTTcuNiw4aDAuOWwzLjUsOGgtMS4xTDEwLDE0SDZsLTAuOSwySDRMNy42LDh6IE04LDkuMUw2LjQsMTNoMy4yTDgsOS4xeiIvPgogICAgPHBhdGggZD0iTTE2LjYsOS44Yy0wLjIsMC4xLTAuNCwwLjEtMC43LDAuMWMtMC4yLDAtMC40LTAuMS0wLjYtMC4yYy0wLjEtMC4xLTAuMi0wLjQtMC4yLTAuNyBjLTAuMywwLjMtMC42LDAuNS0wLjksMC43Yy0wLjMsMC4xLTAuNywwLjItMS4xLDAuMmMtMC4zLDAtMC41LDAtMC43LTAuMWMtMC4yLTAuMS0wLjQtMC4yLTAuNi0wLjNjLTAuMi0wLjEtMC4zLTAuMy0wLjQtMC41IGMtMC4xLTAuMi0wLjEtMC40LTAuMS0wLjdjMC0wLjMsMC4xLTAuNiwwLjItMC44YzAuMS0wLjIsMC4zLTAuNCwwLjQtMC41QzEyLDcsMTIuMiw2LjksMTIuNSw2LjhjMC4yLTAuMSwwLjUtMC4xLDAuNy0wLjIgYzAuMy0wLjEsMC41LTAuMSwwLjctMC4xYzAuMiwwLDAuNC0wLjEsMC42LTAuMWMwLjIsMCwwLjMtMC4xLDAuNC0wLjJjMC4xLTAuMSwwLjItMC4yLDAuMi0wLjRjMC0xLTEuMS0xLTEuMy0xIGMtMC40LDAtMS40LDAtMS40LDEuMmgtMC45YzAtMC40LDAuMS0wLjcsMC4yLTFjMC4xLTAuMiwwLjMtMC40LDAuNS0wLjZjMC4yLTAuMiwwLjUtMC4zLDAuOC0wLjNDMTMuMyw0LDEzLjYsNCwxMy45LDQgYzAuMywwLDAuNSwwLDAuOCwwLjFjMC4zLDAsMC41LDAuMSwwLjcsMC4yYzAuMiwwLjEsMC40LDAuMywwLjUsMC41QzE2LDUsMTYsNS4yLDE2LDUuNnYyLjljMCwwLjIsMCwwLjQsMCwwLjUgYzAsMC4xLDAuMSwwLjIsMC4zLDAuMmMwLjEsMCwwLjIsMCwwLjMsMFY5Ljh6IE0xNS4yLDYuOWMtMS4yLDAuNi0zLjEsMC4yLTMuMSwxLjRjMCwxLjQsMy4xLDEsMy4xLTAuNVY2Ljl6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-check: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxwYXRoIGQ9Ik05IDE2LjE3TDQuODMgMTJsLTEuNDIgMS40MUw5IDE5IDIxIDdsLTEuNDEtMS40MXoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-circle-empty: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEyIDJDNi40NyAyIDIgNi40NyAyIDEyczQuNDcgMTAgMTAgMTAgMTAtNC40NyAxMC0xMFMxNy41MyAyIDEyIDJ6bTAgMThjLTQuNDEgMC04LTMuNTktOC04czMuNTktOCA4LTggOCAzLjU5IDggOC0zLjU5IDgtOCA4eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-circle: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMTggMTgiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPGNpcmNsZSBjeD0iOSIgY3k9IjkiIHI9IjgiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-clear: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8bWFzayBpZD0iZG9udXRIb2xlIj4KICAgIDxyZWN0IHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgZmlsbD0id2hpdGUiIC8+CiAgICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSI4IiBmaWxsPSJibGFjayIvPgogIDwvbWFzaz4KCiAgPGcgY2xhc3M9ImpwLWljb24zIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxyZWN0IGhlaWdodD0iMTgiIHdpZHRoPSIyIiB4PSIxMSIgeT0iMyIgdHJhbnNmb3JtPSJyb3RhdGUoMzE1LCAxMiwgMTIpIi8+CiAgICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIxMCIgbWFzaz0idXJsKCNkb251dEhvbGUpIi8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-close: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbi1ub25lIGpwLWljb24tc2VsZWN0YWJsZS1pbnZlcnNlIGpwLWljb24zLWhvdmVyIiBmaWxsPSJub25lIj4KICAgIDxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjExIi8+CiAgPC9nPgoKICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIGpwLWljb24tYWNjZW50Mi1ob3ZlciIgZmlsbD0iIzYxNjE2MSI+CiAgICA8cGF0aCBkPSJNMTkgNi40MUwxNy41OSA1IDEyIDEwLjU5IDYuNDEgNSA1IDYuNDEgMTAuNTkgMTIgNSAxNy41OSA2LjQxIDE5IDEyIDEzLjQxIDE3LjU5IDE5IDE5IDE3LjU5IDEzLjQxIDEyeiIvPgogIDwvZz4KCiAgPGcgY2xhc3M9ImpwLWljb24tbm9uZSBqcC1pY29uLWJ1c3kiIGZpbGw9Im5vbmUiPgogICAgPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iNyIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-code-check: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBzaGFwZS1yZW5kZXJpbmc9Imdlb21ldHJpY1ByZWNpc2lvbiI+CiAgICA8cGF0aCBkPSJNNi41OSwzLjQxTDIsOEw2LjU5LDEyLjZMOCwxMS4xOEw0LjgyLDhMOCw0LjgyTDYuNTksMy40MU0xMi40MSwzLjQxTDExLDQuODJMMTQuMTgsOEwxMSwxMS4xOEwxMi40MSwxMi42TDE3LDhMMTIuNDEsMy40MU0yMS41OSwxMS41OUwxMy41LDE5LjY4TDkuODMsMTZMOC40MiwxNy40MUwxMy41LDIyLjVMMjMsMTNMMjEuNTksMTEuNTlaIiAvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-code: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjIiIGhlaWdodD0iMjIiIHZpZXdCb3g9IjAgMCAyOCAyOCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CgkJPHBhdGggZD0iTTExLjQgMTguNkw2LjggMTRMMTEuNCA5LjRMMTAgOEw0IDE0TDEwIDIwTDExLjQgMTguNlpNMTYuNiAxOC42TDIxLjIgMTRMMTYuNiA5LjRMMTggOEwyNCAxNEwxOCAyMEwxNi42IDE4LjZWMTguNloiLz4KCTwvZz4KPC9zdmc+Cg==);
  --jp-icon-collapse-all: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGgKICAgICAgICAgICAgZD0iTTggMmMxIDAgMTEgMCAxMiAwczIgMSAyIDJjMCAxIDAgMTEgMCAxMnMwIDItMiAyQzIwIDE0IDIwIDQgMjAgNFMxMCA0IDYgNGMwLTIgMS0yIDItMnoiIC8+CiAgICAgICAgPHBhdGgKICAgICAgICAgICAgZD0iTTE4IDhjMC0xLTEtMi0yLTJTNSA2IDQgNnMtMiAxLTIgMmMwIDEgMCAxMSAwIDEyczEgMiAyIDJjMSAwIDExIDAgMTIgMHMyLTEgMi0yYzAtMSAwLTExIDAtMTJ6bS0yIDB2MTJINFY4eiIgLz4KICAgICAgICA8cGF0aCBkPSJNNiAxM3YyaDh2LTJ6IiAvPgogICAgPC9nPgo8L3N2Zz4K);
  --jp-icon-console: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwMCAyMDAiPgogIDxnIGNsYXNzPSJqcC1jb25zb2xlLWljb24tYmFja2dyb3VuZC1jb2xvciBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiMwMjg4RDEiPgogICAgPHBhdGggZD0iTTIwIDE5LjhoMTYwdjE1OS45SDIweiIvPgogIDwvZz4KICA8ZyBjbGFzcz0ianAtY29uc29sZS1pY29uLWNvbG9yIGpwLWljb24tc2VsZWN0YWJsZS1pbnZlcnNlIiBmaWxsPSIjZmZmIj4KICAgIDxwYXRoIGQ9Ik0xMDUgMTI3LjNoNDB2MTIuOGgtNDB6TTUxLjEgNzdMNzQgOTkuOWwtMjMuMyAyMy4zIDEwLjUgMTAuNSAyMy4zLTIzLjNMOTUgOTkuOSA4NC41IDg5LjQgNjEuNiA2Ni41eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-copy: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMTggMTgiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTExLjksMUgzLjJDMi40LDEsMS43LDEuNywxLjcsMi41djEwLjJoMS41VjIuNWg4LjdWMXogTTE0LjEsMy45aC04Yy0wLjgsMC0xLjUsMC43LTEuNSwxLjV2MTAuMmMwLDAuOCwwLjcsMS41LDEuNSwxLjVoOCBjMC44LDAsMS41LTAuNywxLjUtMS41VjUuNEMxNS41LDQuNiwxNC45LDMuOSwxNC4xLDMuOXogTTE0LjEsMTUuNWgtOFY1LjRoOFYxNS41eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-copyright: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGVuYWJsZS1iYWNrZ3JvdW5kPSJuZXcgMCAwIDI0IDI0IiBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCI+CiAgPGcgY2xhc3M9ImpwLWljb24zIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxwYXRoIGQ9Ik0xMS44OCw5LjE0YzEuMjgsMC4wNiwxLjYxLDEuMTUsMS42MywxLjY2aDEuNzljLTAuMDgtMS45OC0xLjQ5LTMuMTktMy40NS0zLjE5QzkuNjQsNy42MSw4LDksOCwxMi4xNCBjMCwxLjk0LDAuOTMsNC4yNCwzLjg0LDQuMjRjMi4yMiwwLDMuNDEtMS42NSwzLjQ0LTIuOTVoLTEuNzljLTAuMDMsMC41OS0wLjQ1LDEuMzgtMS42MywxLjQ0QzEwLjU1LDE0LjgzLDEwLDEzLjgxLDEwLDEyLjE0IEMxMCw5LjI1LDExLjI4LDkuMTYsMTEuODgsOS4xNHogTTEyLDJDNi40OCwyLDIsNi40OCwyLDEyczQuNDgsMTAsMTAsMTBzMTAtNC40OCwxMC0xMFMxNy41MiwyLDEyLDJ6IE0xMiwyMGMtNC40MSwwLTgtMy41OS04LTggczMuNTktOCw4LThzOCwzLjU5LDgsOFMxNi40MSwyMCwxMiwyMHoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-cut: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTkuNjQgNy42NGMuMjMtLjUuMzYtMS4wNS4zNi0xLjY0IDAtMi4yMS0xLjc5LTQtNC00UzIgMy43OSAyIDZzMS43OSA0IDQgNGMuNTkgMCAxLjE0LS4xMyAxLjY0LS4zNkwxMCAxMmwtMi4zNiAyLjM2QzcuMTQgMTQuMTMgNi41OSAxNCA2IDE0Yy0yLjIxIDAtNCAxLjc5LTQgNHMxLjc5IDQgNCA0IDQtMS43OSA0LTRjMC0uNTktLjEzLTEuMTQtLjM2LTEuNjRMMTIgMTRsNyA3aDN2LTFMOS42NCA3LjY0ek02IDhjLTEuMSAwLTItLjg5LTItMnMuOS0yIDItMiAyIC44OSAyIDItLjkgMi0yIDJ6bTAgMTJjLTEuMSAwLTItLjg5LTItMnMuOS0yIDItMiAyIC44OSAyIDItLjkgMi0yIDJ6bTYtNy41Yy0uMjggMC0uNS0uMjItLjUtLjVzLjIyLS41LjUtLjUuNS4yMi41LjUtLjIyLjUtLjUuNXpNMTkgM2wtNiA2IDIgMiA3LTdWM3oiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-delete: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjE2cHgiIGhlaWdodD0iMTZweCI+CiAgICA8cGF0aCBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIiAvPgogICAgPHBhdGggY2xhc3M9ImpwLWljb24zIiBmaWxsPSIjNjI2MjYyIiBkPSJNNiAxOWMwIDEuMS45IDIgMiAyaDhjMS4xIDAgMi0uOSAyLTJWN0g2djEyek0xOSA0aC0zLjVsLTEtMWgtNWwtMSAxSDV2MmgxNFY0eiIgLz4KPC9zdmc+Cg==);
  --jp-icon-download: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTE5IDloLTRWM0g5djZINWw3IDcgNy03ek01IDE4djJoMTR2LTJINXoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-duplicate: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTQiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxNCAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggY2xhc3M9ImpwLWljb24zIiBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGNsaXAtcnVsZT0iZXZlbm9kZCIgZD0iTTIuNzk5OTggMC44NzVIOC44OTU4MkM5LjIwMDYxIDAuODc1IDkuNDQ5OTggMS4xMzkxNCA5LjQ0OTk4IDEuNDYxOThDOS40NDk5OCAxLjc4NDgyIDkuMjAwNjEgMi4wNDg5NiA4Ljg5NTgyIDIuMDQ4OTZIMy4zNTQxNUMzLjA0OTM2IDIuMDQ4OTYgMi43OTk5OCAyLjMxMzEgMi43OTk5OCAyLjYzNTk0VjkuNjc5NjlDMi43OTk5OCAxMC4wMDI1IDIuNTUwNjEgMTAuMjY2NyAyLjI0NTgyIDEwLjI2NjdDMS45NDEwMyAxMC4yNjY3IDEuNjkxNjUgMTAuMDAyNSAxLjY5MTY1IDkuNjc5NjlWMi4wNDg5NkMxLjY5MTY1IDEuNDAzMjggMi4xOTA0IDAuODc1IDIuNzk5OTggMC44NzVaTTUuMzY2NjUgMTEuOVY0LjU1SDExLjA4MzNWMTEuOUg1LjM2NjY1Wk00LjE0MTY1IDQuMTQxNjdDNC4xNDE2NSAzLjY5MDYzIDQuNTA3MjggMy4zMjUgNC45NTgzMiAzLjMyNUgxMS40OTE3QzExLjk0MjcgMy4zMjUgMTIuMzA4MyAzLjY5MDYzIDEyLjMwODMgNC4xNDE2N1YxMi4zMDgzQzEyLjMwODMgMTIuNzU5NCAxMS45NDI3IDEzLjEyNSAxMS40OTE3IDEzLjEyNUg0Ljk1ODMyQzQuNTA3MjggMTMuMTI1IDQuMTQxNjUgMTIuNzU5NCA0LjE0MTY1IDEyLjMwODNWNC4xNDE2N1oiIGZpbGw9IiM2MTYxNjEiLz4KPHBhdGggY2xhc3M9ImpwLWljb24zIiBkPSJNOS40MzU3NCA4LjI2NTA3SDguMzY0MzFWOS4zMzY1QzguMzY0MzEgOS40NTQzNSA4LjI2Nzg4IDkuNTUwNzggOC4xNTAwMiA5LjU1MDc4QzguMDMyMTcgOS41NTA3OCA3LjkzNTc0IDkuNDU0MzUgNy45MzU3NCA5LjMzNjVWOC4yNjUwN0g2Ljg2NDMxQzYuNzQ2NDUgOC4yNjUwNyA2LjY1MDAyIDguMTY4NjQgNi42NTAwMiA4LjA1MDc4QzYuNjUwMDIgNy45MzI5MiA2Ljc0NjQ1IDcuODM2NSA2Ljg2NDMxIDcuODM2NUg3LjkzNTc0VjYuNzY1MDdDNy45MzU3NCA2LjY0NzIxIDguMDMyMTcgNi41NTA3OCA4LjE1MDAyIDYuNTUwNzhDOC4yNjc4OCA2LjU1MDc4IDguMzY0MzEgNi42NDcyMSA4LjM2NDMxIDYuNzY1MDdWNy44MzY1SDkuNDM1NzRDOS41NTM2IDcuODM2NSA5LjY1MDAyIDcuOTMyOTIgOS42NTAwMiA4LjA1MDc4QzkuNjUwMDIgOC4xNjg2NCA5LjU1MzYgOC4yNjUwNyA5LjQzNTc0IDguMjY1MDdaIiBmaWxsPSIjNjE2MTYxIiBzdHJva2U9IiM2MTYxNjEiIHN0cm9rZS13aWR0aD0iMC41Ii8+Cjwvc3ZnPgo=);
  --jp-icon-edit: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTMgMTcuMjVWMjFoMy43NUwxNy44MSA5Ljk0bC0zLjc1LTMuNzVMMyAxNy4yNXpNMjAuNzEgNy4wNGMuMzktLjM5LjM5LTEuMDIgMC0xLjQxbC0yLjM0LTIuMzRjLS4zOS0uMzktMS4wMi0uMzktMS40MSAwbC0xLjgzIDEuODMgMy43NSAzLjc1IDEuODMtMS44M3oiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-ellipses: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPGNpcmNsZSBjeD0iNSIgY3k9IjEyIiByPSIyIi8+CiAgICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIyIi8+CiAgICA8Y2lyY2xlIGN4PSIxOSIgY3k9IjEyIiByPSIyIi8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-error: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KPGcgY2xhc3M9ImpwLWljb24zIiBmaWxsPSIjNjE2MTYxIj48Y2lyY2xlIGN4PSIxMiIgY3k9IjE5IiByPSIyIi8+PHBhdGggZD0iTTEwIDNoNHYxMmgtNHoiLz48L2c+CjxwYXRoIGZpbGw9Im5vbmUiIGQ9Ik0wIDBoMjR2MjRIMHoiLz4KPC9zdmc+Cg==);
  --jp-icon-expand-all: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGgKICAgICAgICAgICAgZD0iTTggMmMxIDAgMTEgMCAxMiAwczIgMSAyIDJjMCAxIDAgMTEgMCAxMnMwIDItMiAyQzIwIDE0IDIwIDQgMjAgNFMxMCA0IDYgNGMwLTIgMS0yIDItMnoiIC8+CiAgICAgICAgPHBhdGgKICAgICAgICAgICAgZD0iTTE4IDhjMC0xLTEtMi0yLTJTNSA2IDQgNnMtMiAxLTIgMmMwIDEgMCAxMSAwIDEyczEgMiAyIDJjMSAwIDExIDAgMTIgMHMyLTEgMi0yYzAtMSAwLTExIDAtMTJ6bS0yIDB2MTJINFY4eiIgLz4KICAgICAgICA8cGF0aCBkPSJNMTEgMTBIOXYzSDZ2MmgzdjNoMnYtM2gzdi0yaC0zeiIgLz4KICAgIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-extension: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTIwLjUgMTFIMTlWN2MwLTEuMS0uOS0yLTItMmgtNFYzLjVDMTMgMi4xMiAxMS44OCAxIDEwLjUgMVM4IDIuMTIgOCAzLjVWNUg0Yy0xLjEgMC0xLjk5LjktMS45OSAydjMuOEgzLjVjMS40OSAwIDIuNyAxLjIxIDIuNyAyLjdzLTEuMjEgMi43LTIuNyAyLjdIMlYyMGMwIDEuMS45IDIgMiAyaDMuOHYtMS41YzAtMS40OSAxLjIxLTIuNyAyLjctMi43IDEuNDkgMCAyLjcgMS4yMSAyLjcgMi43VjIySDE3YzEuMSAwIDItLjkgMi0ydi00aDEuNWMxLjM4IDAgMi41LTEuMTIgMi41LTIuNVMyMS44OCAxMSAyMC41IDExeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-fast-forward: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTQgMThsOC41LTZMNCA2djEyem05LTEydjEybDguNS02TDEzIDZ6Ii8+CiAgICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-file-upload: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTkgMTZoNnYtNmg0bC03LTctNyA3aDR6bS00IDJoMTR2Mkg1eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-file: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMTkuMyA4LjJsLTUuNS01LjVjLS4zLS4zLS43LS41LTEuMi0uNUgzLjljLS44LjEtMS42LjktMS42IDEuOHYxNC4xYzAgLjkuNyAxLjYgMS42IDEuNmgxNC4yYy45IDAgMS42LS43IDEuNi0xLjZWOS40Yy4xLS41LS4xLS45LS40LTEuMnptLTUuOC0zLjNsMy40IDMuNmgtMy40VjQuOXptMy45IDEyLjdINC43Yy0uMSAwLS4yIDAtLjItLjJWNC43YzAtLjIuMS0uMy4yLS4zaDcuMnY0LjRzMCAuOC4zIDEuMWMuMy4zIDEuMS4zIDEuMS4zaDQuM3Y3LjJzLS4xLjItLjIuMnoiLz4KPC9zdmc+Cg==);
  --jp-icon-filter-dot: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiNGRkYiPgogICAgPHBhdGggZD0iTTE0LDEyVjE5Ljg4QzE0LjA0LDIwLjE4IDEzLjk0LDIwLjUgMTMuNzEsMjAuNzFDMTMuMzIsMjEuMSAxMi42OSwyMS4xIDEyLjMsMjAuNzFMMTAuMjksMTguN0MxMC4wNiwxOC40NyA5Ljk2LDE4LjE2IDEwLDE3Ljg3VjEySDkuOTdMNC4yMSw0LjYyQzMuODcsNC4xOSAzLjk1LDMuNTYgNC4zOCwzLjIyQzQuNTcsMy4wOCA0Ljc4LDMgNSwzVjNIMTlWM0MxOS4yMiwzIDE5LjQzLDMuMDggMTkuNjIsMy4yMkMyMC4wNSwzLjU2IDIwLjEzLDQuMTkgMTkuNzksNC42MkwxNC4wMywxMkgxNFoiIC8+CiAgPC9nPgogIDxnIGNsYXNzPSJqcC1pY29uLWRvdCIgZmlsbD0iI0ZGRiI+CiAgICA8Y2lyY2xlIGN4PSIxOCIgY3k9IjE3IiByPSIzIj48L2NpcmNsZT4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-filter-list: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEwIDE4aDR2LTJoLTR2MnpNMyA2djJoMThWNkgzem0zIDdoMTJ2LTJINnYyeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-filter: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiNGRkYiPgogICAgPHBhdGggZD0iTTE0LDEyVjE5Ljg4QzE0LjA0LDIwLjE4IDEzLjk0LDIwLjUgMTMuNzEsMjAuNzFDMTMuMzIsMjEuMSAxMi42OSwyMS4xIDEyLjMsMjAuNzFMMTAuMjksMTguN0MxMC4wNiwxOC40NyA5Ljk2LDE4LjE2IDEwLDE3Ljg3VjEySDkuOTdMNC4yMSw0LjYyQzMuODcsNC4xOSAzLjk1LDMuNTYgNC4zOCwzLjIyQzQuNTcsMy4wOCA0Ljc4LDMgNSwzVjNIMTlWM0MxOS4yMiwzIDE5LjQzLDMuMDggMTkuNjIsMy4yMkMyMC4wNSwzLjU2IDIwLjEzLDQuMTkgMTkuNzksNC42MkwxNC4wMywxMkgxNFoiIC8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-folder-favorite: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGhlaWdodD0iMjRweCIgdmlld0JveD0iMCAwIDI0IDI0IiB3aWR0aD0iMjRweCIgZmlsbD0iIzAwMDAwMCI+CiAgPHBhdGggZD0iTTAgMGgyNHYyNEgwVjB6IiBmaWxsPSJub25lIi8+PHBhdGggY2xhc3M9ImpwLWljb24zIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iIzYxNjE2MSIgZD0iTTIwIDZoLThsLTItMkg0Yy0xLjEgMC0yIC45LTIgMnYxMmMwIDEuMS45IDIgMiAyaDE2YzEuMSAwIDItLjkgMi0yVjhjMC0xLjEtLjktMi0yLTJ6bS0yLjA2IDExTDE1IDE1LjI4IDEyLjA2IDE3bC43OC0zLjMzLTIuNTktMi4yNCAzLjQxLS4yOUwxNSA4bDEuMzQgMy4xNCAzLjQxLjI5LTIuNTkgMi4yNC43OCAzLjMzeiIvPgo8L3N2Zz4K);
  --jp-icon-folder: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMTAgNEg0Yy0xLjEgMC0xLjk5LjktMS45OSAyTDIgMThjMCAxLjEuOSAyIDIgMmgxNmMxLjEgMCAyLS45IDItMlY4YzAtMS4xLS45LTItMi0yaC04bC0yLTJ6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-home: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGhlaWdodD0iMjRweCIgdmlld0JveD0iMCAwIDI0IDI0IiB3aWR0aD0iMjRweCIgZmlsbD0iIzAwMDAwMCI+CiAgPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIvPjxwYXRoIGNsYXNzPSJqcC1pY29uMyBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiM2MTYxNjEiIGQ9Ik0xMCAyMHYtNmg0djZoNXYtOGgzTDEyIDMgMiAxMmgzdjh6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-html5: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDUxMiA1MTIiPgogIDxwYXRoIGNsYXNzPSJqcC1pY29uMCBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiMwMDAiIGQ9Ik0xMDguNCAwaDIzdjIyLjhoMjEuMlYwaDIzdjY5aC0yM1Y0NmgtMjF2MjNoLTIzLjJNMjA2IDIzaC0yMC4zVjBoNjMuN3YyM0gyMjl2NDZoLTIzbTUzLjUtNjloMjQuMWwxNC44IDI0LjNMMzEzLjIgMGgyNC4xdjY5aC0yM1YzNC44bC0xNi4xIDI0LjgtMTYuMS0yNC44VjY5aC0yMi42bTg5LjItNjloMjN2NDYuMmgzMi42VjY5aC01NS42Ii8+CiAgPHBhdGggY2xhc3M9ImpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iI2U0NGQyNiIgZD0iTTEwNy42IDQ3MWwtMzMtMzcwLjRoMzYyLjhsLTMzIDM3MC4yTDI1NS43IDUxMiIvPgogIDxwYXRoIGNsYXNzPSJqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiNmMTY1MjkiIGQ9Ik0yNTYgNDgwLjVWMTMxaDE0OC4zTDM3NiA0NDciLz4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1zZWxlY3RhYmxlLWludmVyc2UiIGZpbGw9IiNlYmViZWIiIGQ9Ik0xNDIgMTc2LjNoMTE0djQ1LjRoLTY0LjJsNC4yIDQ2LjVoNjB2NDUuM0gxNTQuNG0yIDIyLjhIMjAybDMuMiAzNi4zIDUwLjggMTMuNnY0Ny40bC05My4yLTI2Ii8+CiAgPHBhdGggY2xhc3M9ImpwLWljb24tc2VsZWN0YWJsZS1pbnZlcnNlIiBmaWxsPSIjZmZmIiBkPSJNMzY5LjYgMTc2LjNIMjU1Ljh2NDUuNGgxMDkuNm0tNC4xIDQ2LjVIMjU1Ljh2NDUuNGg1NmwtNS4zIDU5LTUwLjcgMTMuNnY0Ny4ybDkzLTI1LjgiLz4KPC9zdmc+Cg==);
  --jp-icon-image: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1icmFuZDQganAtaWNvbi1zZWxlY3RhYmxlLWludmVyc2UiIGZpbGw9IiNGRkYiIGQ9Ik0yLjIgMi4yaDE3LjV2MTcuNUgyLjJ6Ii8+CiAgPHBhdGggY2xhc3M9ImpwLWljb24tYnJhbmQwIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iIzNGNTFCNSIgZD0iTTIuMiAyLjJ2MTcuNWgxNy41bC4xLTE3LjVIMi4yem0xMi4xIDIuMmMxLjIgMCAyLjIgMSAyLjIgMi4ycy0xIDIuMi0yLjIgMi4yLTIuMi0xLTIuMi0yLjIgMS0yLjIgMi4yLTIuMnpNNC40IDE3LjZsMy4zLTguOCAzLjMgNi42IDIuMi0zLjIgNC40IDUuNEg0LjR6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-info: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDUwLjk3OCA1MC45NzgiPgoJPGcgY2xhc3M9ImpwLWljb24zIiBmaWxsPSIjNjE2MTYxIj4KCQk8cGF0aCBkPSJNNDMuNTIsNy40NThDMzguNzExLDIuNjQ4LDMyLjMwNywwLDI1LjQ4OSwwQzE4LjY3LDAsMTIuMjY2LDIuNjQ4LDcuNDU4LDcuNDU4CgkJCWMtOS45NDMsOS45NDEtOS45NDMsMjYuMTE5LDAsMzYuMDYyYzQuODA5LDQuODA5LDExLjIxMiw3LjQ1NiwxOC4wMzEsNy40NThjMCwwLDAuMDAxLDAsMC4wMDIsMAoJCQljNi44MTYsMCwxMy4yMjEtMi42NDgsMTguMDI5LTcuNDU4YzQuODA5LTQuODA5LDcuNDU3LTExLjIxMiw3LjQ1Ny0xOC4wM0M1MC45NzcsMTguNjcsNDguMzI4LDEyLjI2Niw0My41Miw3LjQ1OHoKCQkJIE00Mi4xMDYsNDIuMTA1Yy00LjQzMiw0LjQzMS0xMC4zMzIsNi44NzItMTYuNjE1LDYuODcyaC0wLjAwMmMtNi4yODUtMC4wMDEtMTIuMTg3LTIuNDQxLTE2LjYxNy02Ljg3MgoJCQljLTkuMTYyLTkuMTYzLTkuMTYyLTI0LjA3MSwwLTMzLjIzM0MxMy4zMDMsNC40NCwxOS4yMDQsMiwyNS40ODksMmM2LjI4NCwwLDEyLjE4NiwyLjQ0LDE2LjYxNyw2Ljg3MgoJCQljNC40MzEsNC40MzEsNi44NzEsMTAuMzMyLDYuODcxLDE2LjYxN0M0OC45NzcsMzEuNzcyLDQ2LjUzNiwzNy42NzUsNDIuMTA2LDQyLjEwNXoiLz4KCQk8cGF0aCBkPSJNMjMuNTc4LDMyLjIxOGMtMC4wMjMtMS43MzQsMC4xNDMtMy4wNTksMC40OTYtMy45NzJjMC4zNTMtMC45MTMsMS4xMS0xLjk5NywyLjI3Mi0zLjI1MwoJCQljMC40NjgtMC41MzYsMC45MjMtMS4wNjIsMS4zNjctMS41NzVjMC42MjYtMC43NTMsMS4xMDQtMS40NzgsMS40MzYtMi4xNzVjMC4zMzEtMC43MDcsMC40OTUtMS41NDEsMC40OTUtMi41CgkJCWMwLTEuMDk2LTAuMjYtMi4wODgtMC43NzktMi45NzljLTAuNTY1LTAuODc5LTEuNTAxLTEuMzM2LTIuODA2LTEuMzY5Yy0xLjgwMiwwLjA1Ny0yLjk4NSwwLjY2Ny0zLjU1LDEuODMyCgkJCWMtMC4zMDEsMC41MzUtMC41MDMsMS4xNDEtMC42MDcsMS44MTRjLTAuMTM5LDAuNzA3LTAuMjA3LDEuNDMyLTAuMjA3LDIuMTc0aC0yLjkzN2MtMC4wOTEtMi4yMDgsMC40MDctNC4xMTQsMS40OTMtNS43MTkKCQkJYzEuMDYyLTEuNjQsMi44NTUtMi40ODEsNS4zNzgtMi41MjdjMi4xNiwwLjAyMywzLjg3NCwwLjYwOCw1LjE0MSwxLjc1OGMxLjI3OCwxLjE2LDEuOTI5LDIuNzY0LDEuOTUsNC44MTEKCQkJYzAsMS4xNDItMC4xMzcsMi4xMTEtMC40MSwyLjkxMWMtMC4zMDksMC44NDUtMC43MzEsMS41OTMtMS4yNjgsMi4yNDNjLTAuNDkyLDAuNjUtMS4wNjgsMS4zMTgtMS43MywyLjAwMgoJCQljLTAuNjUsMC42OTctMS4zMTMsMS40NzktMS45ODcsMi4zNDZjLTAuMjM5LDAuMzc3LTAuNDI5LDAuNzc3LTAuNTY1LDEuMTk5Yy0wLjE2LDAuOTU5LTAuMjE3LDEuOTUxLTAuMTcxLDIuOTc5CgkJCUMyNi41ODksMzIuMjE4LDIzLjU3OCwzMi4yMTgsMjMuNTc4LDMyLjIxOHogTTIzLjU3OCwzOC4yMnYtMy40ODRoMy4wNzZ2My40ODRIMjMuNTc4eiIvPgoJPC9nPgo8L3N2Zz4K);
  --jp-icon-inspector: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaW5zcGVjdG9yLWljb24tY29sb3IganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMjAgNEg0Yy0xLjEgMC0xLjk5LjktMS45OSAyTDIgMThjMCAxLjEuOSAyIDIgMmgxNmMxLjEgMCAyLS45IDItMlY2YzAtMS4xLS45LTItMi0yem0tNSAxNEg0di00aDExdjR6bTAtNUg0VjloMTF2NHptNSA1aC00VjloNHY5eiIvPgo8L3N2Zz4K);
  --jp-icon-json: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8ZyBjbGFzcz0ianAtanNvbi1pY29uLWNvbG9yIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iI0Y5QTgyNSI+CiAgICA8cGF0aCBkPSJNMjAuMiAxMS44Yy0xLjYgMC0xLjcuNS0xLjcgMSAwIC40LjEuOS4xIDEuMy4xLjUuMS45LjEgMS4zIDAgMS43LTEuNCAyLjMtMy41IDIuM2gtLjl2LTEuOWguNWMxLjEgMCAxLjQgMCAxLjQtLjggMC0uMyAwLS42LS4xLTEgMC0uNC0uMS0uOC0uMS0xLjIgMC0xLjMgMC0xLjggMS4zLTItMS4zLS4yLTEuMy0uNy0xLjMtMiAwLS40LjEtLjguMS0xLjIuMS0uNC4xLS43LjEtMSAwLS44LS40LS43LTEuNC0uOGgtLjVWNC4xaC45YzIuMiAwIDMuNS43IDMuNSAyLjMgMCAuNC0uMS45LS4xIDEuMy0uMS41LS4xLjktLjEgMS4zIDAgLjUuMiAxIDEuNyAxdjEuOHpNMS44IDEwLjFjMS42IDAgMS43LS41IDEuNy0xIDAtLjQtLjEtLjktLjEtMS4zLS4xLS41LS4xLS45LS4xLTEuMyAwLTEuNiAxLjQtMi4zIDMuNS0yLjNoLjl2MS45aC0uNWMtMSAwLTEuNCAwLTEuNC44IDAgLjMgMCAuNi4xIDEgMCAuMi4xLjYuMSAxIDAgMS4zIDAgMS44LTEuMyAyQzYgMTEuMiA2IDExLjcgNiAxM2MwIC40LS4xLjgtLjEgMS4yLS4xLjMtLjEuNy0uMSAxIDAgLjguMy44IDEuNC44aC41djEuOWgtLjljLTIuMSAwLTMuNS0uNi0zLjUtMi4zIDAtLjQuMS0uOS4xLTEuMy4xLS41LjEtLjkuMS0xLjMgMC0uNS0uMi0xLTEuNy0xdi0xLjl6Ii8+CiAgICA8Y2lyY2xlIGN4PSIxMSIgY3k9IjEzLjgiIHI9IjIuMSIvPgogICAgPGNpcmNsZSBjeD0iMTEiIGN5PSI4LjIiIHI9IjIuMSIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-julia: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDMyNSAzMDAiPgogIDxnIGNsYXNzPSJqcC1icmFuZDAganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjY2IzYzMzIj4KICAgIDxwYXRoIGQ9Ik0gMTUwLjg5ODQzOCAyMjUgQyAxNTAuODk4NDM4IDI2Ni40MjE4NzUgMTE3LjMyMDMxMiAzMDAgNzUuODk4NDM4IDMwMCBDIDM0LjQ3NjU2MiAzMDAgMC44OTg0MzggMjY2LjQyMTg3NSAwLjg5ODQzOCAyMjUgQyAwLjg5ODQzOCAxODMuNTc4MTI1IDM0LjQ3NjU2MiAxNTAgNzUuODk4NDM4IDE1MCBDIDExNy4zMjAzMTIgMTUwIDE1MC44OTg0MzggMTgzLjU3ODEyNSAxNTAuODk4NDM4IDIyNSIvPgogIDwvZz4KICA8ZyBjbGFzcz0ianAtYnJhbmQwIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iIzM4OTgyNiI+CiAgICA8cGF0aCBkPSJNIDIzNy41IDc1IEMgMjM3LjUgMTE2LjQyMTg3NSAyMDMuOTIxODc1IDE1MCAxNjIuNSAxNTAgQyAxMjEuMDc4MTI1IDE1MCA4Ny41IDExNi40MjE4NzUgODcuNSA3NSBDIDg3LjUgMzMuNTc4MTI1IDEyMS4wNzgxMjUgMCAxNjIuNSAwIEMgMjAzLjkyMTg3NSAwIDIzNy41IDMzLjU3ODEyNSAyMzcuNSA3NSIvPgogIDwvZz4KICA8ZyBjbGFzcz0ianAtYnJhbmQwIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iIzk1NThiMiI+CiAgICA8cGF0aCBkPSJNIDMyNC4xMDE1NjIgMjI1IEMgMzI0LjEwMTU2MiAyNjYuNDIxODc1IDI5MC41MjM0MzggMzAwIDI0OS4xMDE1NjIgMzAwIEMgMjA3LjY3OTY4OCAzMDAgMTc0LjEwMTU2MiAyNjYuNDIxODc1IDE3NC4xMDE1NjIgMjI1IEMgMTc0LjEwMTU2MiAxODMuNTc4MTI1IDIwNy42Nzk2ODggMTUwIDI0OS4xMDE1NjIgMTUwIEMgMjkwLjUyMzQzOCAxNTAgMzI0LjEwMTU2MiAxODMuNTc4MTI1IDMyNC4xMDE1NjIgMjI1Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-jupyter-favicon: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTUyIiBoZWlnaHQ9IjE2NSIgdmlld0JveD0iMCAwIDE1MiAxNjUiIHZlcnNpb249IjEuMSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgPGcgY2xhc3M9ImpwLWp1cHl0ZXItaWNvbi1jb2xvciIgZmlsbD0iI0YzNzcyNiI+CiAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgwLjA3ODk0NywgMTEwLjU4MjkyNykiIGQ9Ik03NS45NDIyODQyLDI5LjU4MDQ1NjEgQzQzLjMwMjM5NDcsMjkuNTgwNDU2MSAxNC43OTY3ODMyLDE3LjY1MzQ2MzQgMCwwIEM1LjUxMDgzMjExLDE1Ljg0MDY4MjkgMTUuNzgxNTM4OSwyOS41NjY3NzMyIDI5LjM5MDQ5NDcsMzkuMjc4NDE3MSBDNDIuOTk5Nyw0OC45ODk4NTM3IDU5LjI3MzcsNTQuMjA2NzgwNSA3NS45NjA1Nzg5LDU0LjIwNjc4MDUgQzkyLjY0NzQ1NzksNTQuMjA2NzgwNSAxMDguOTIxNDU4LDQ4Ljk4OTg1MzcgMTIyLjUzMDY2MywzOS4yNzg0MTcxIEMxMzYuMTM5NDUzLDI5LjU2Njc3MzIgMTQ2LjQxMDI4NCwxNS44NDA2ODI5IDE1MS45MjExNTgsMCBDMTM3LjA4Nzg2OCwxNy42NTM0NjM0IDEwOC41ODI1ODksMjkuNTgwNDU2MSA3NS45NDIyODQyLDI5LjU4MDQ1NjEgTDc1Ljk0MjI4NDIsMjkuNTgwNDU2MSBaIiAvPgogICAgPHBhdGggdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMC4wMzczNjgsIDAuNzA0ODc4KSIgZD0iTTc1Ljk3ODQ1NzksMjQuNjI2NDA3MyBDMTA4LjYxODc2MywyNC42MjY0MDczIDEzNy4xMjQ0NTgsMzYuNTUzNDQxNSAxNTEuOTIxMTU4LDU0LjIwNjc4MDUgQzE0Ni40MTAyODQsMzguMzY2MjIyIDEzNi4xMzk0NTMsMjQuNjQwMTMxNyAxMjIuNTMwNjYzLDE0LjkyODQ4NzggQzEwOC45MjE0NTgsNS4yMTY4NDM5IDkyLjY0NzQ1NzksMCA3NS45NjA1Nzg5LDAgQzU5LjI3MzcsMCA0Mi45OTk3LDUuMjE2ODQzOSAyOS4zOTA0OTQ3LDE0LjkyODQ4NzggQzE1Ljc4MTUzODksMjQuNjQwMTMxNyA1LjUxMDgzMjExLDM4LjM2NjIyMiAwLDU0LjIwNjc4MDUgQzE0LjgzMzA4MTYsMzYuNTg5OTI5MyA0My4zMzg1Njg0LDI0LjYyNjQwNzMgNzUuOTc4NDU3OSwyNC42MjY0MDczIEw3NS45Nzg0NTc5LDI0LjYyNjQwNzMgWiIgLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-jupyter: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMzkiIGhlaWdodD0iNTEiIHZpZXdCb3g9IjAgMCAzOSA1MSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgtMTYzOCAtMjI4MSkiPgogICAgIDxnIGNsYXNzPSJqcC1qdXB5dGVyLWljb24tY29sb3IiIGZpbGw9IiNGMzc3MjYiPgogICAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxNjM5Ljc0IDIzMTEuOTgpIiBkPSJNIDE4LjI2NDYgNy4xMzQxMUMgMTAuNDE0NSA3LjEzNDExIDMuNTU4NzIgNC4yNTc2IDAgMEMgMS4zMjUzOSAzLjgyMDQgMy43OTU1NiA3LjEzMDgxIDcuMDY4NiA5LjQ3MzAzQyAxMC4zNDE3IDExLjgxNTIgMTQuMjU1NyAxMy4wNzM0IDE4LjI2OSAxMy4wNzM0QyAyMi4yODIzIDEzLjA3MzQgMjYuMTk2MyAxMS44MTUyIDI5LjQ2OTQgOS40NzMwM0MgMzIuNzQyNCA3LjEzMDgxIDM1LjIxMjYgMy44MjA0IDM2LjUzOCAwQyAzMi45NzA1IDQuMjU3NiAyNi4xMTQ4IDcuMTM0MTEgMTguMjY0NiA3LjEzNDExWiIvPgogICAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxNjM5LjczIDIyODUuNDgpIiBkPSJNIDE4LjI3MzMgNS45MzkzMUMgMjYuMTIzNSA1LjkzOTMxIDMyLjk3OTMgOC44MTU4MyAzNi41MzggMTMuMDczNEMgMzUuMjEyNiA5LjI1MzAzIDMyLjc0MjQgNS45NDI2MiAyOS40Njk0IDMuNjAwNEMgMjYuMTk2MyAxLjI1ODE4IDIyLjI4MjMgMCAxOC4yNjkgMEMgMTQuMjU1NyAwIDEwLjM0MTcgMS4yNTgxOCA3LjA2ODYgMy42MDA0QyAzLjc5NTU2IDUuOTQyNjIgMS4zMjUzOSA5LjI1MzAzIDAgMTMuMDczNEMgMy41Njc0NSA4LjgyNDYzIDEwLjQyMzIgNS45MzkzMSAxOC4yNzMzIDUuOTM5MzFaIi8+CiAgICA8L2c+CiAgICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxNjY5LjMgMjI4MS4zMSkiIGQ9Ik0gNS44OTM1MyAyLjg0NEMgNS45MTg4OSAzLjQzMTY1IDUuNzcwODUgNC4wMTM2NyA1LjQ2ODE1IDQuNTE2NDVDIDUuMTY1NDUgNS4wMTkyMiA0LjcyMTY4IDUuNDIwMTUgNC4xOTI5OSA1LjY2ODUxQyAzLjY2NDMgNS45MTY4OCAzLjA3NDQ0IDYuMDAxNTEgMi40OTgwNSA1LjkxMTcxQyAxLjkyMTY2IDUuODIxOSAxLjM4NDYzIDUuNTYxNyAwLjk1NDg5OCA1LjE2NDAxQyAwLjUyNTE3IDQuNzY2MzMgMC4yMjIwNTYgNC4yNDkwMyAwLjA4MzkwMzcgMy42Nzc1N0MgLTAuMDU0MjQ4MyAzLjEwNjExIC0wLjAyMTIzIDIuNTA2MTcgMC4xNzg3ODEgMS45NTM2NEMgMC4zNzg3OTMgMS40MDExIDAuNzM2ODA5IDAuOTIwODE3IDEuMjA3NTQgMC41NzM1MzhDIDEuNjc4MjYgMC4yMjYyNTkgMi4yNDA1NSAwLjAyNzU5MTkgMi44MjMyNiAwLjAwMjY3MjI5QyAzLjYwMzg5IC0wLjAzMDcxMTUgNC4zNjU3MyAwLjI0OTc4OSA0Ljk0MTQyIDAuNzgyNTUxQyA1LjUxNzExIDEuMzE1MzEgNS44NTk1NiAyLjA1Njc2IDUuODkzNTMgMi44NDRaIi8+CiAgICAgIDxwYXRoIHRyYW5zZm9ybT0idHJhbnNsYXRlKDE2MzkuOCAyMzIzLjgxKSIgZD0iTSA3LjQyNzg5IDMuNTgzMzhDIDcuNDYwMDggNC4zMjQzIDcuMjczNTUgNS4wNTgxOSA2Ljg5MTkzIDUuNjkyMTNDIDYuNTEwMzEgNi4zMjYwNyA1Ljk1MDc1IDYuODMxNTYgNS4yODQxMSA3LjE0NDZDIDQuNjE3NDcgNy40NTc2MyAzLjg3MzcxIDcuNTY0MTQgMy4xNDcwMiA3LjQ1MDYzQyAyLjQyMDMyIDcuMzM3MTIgMS43NDMzNiA3LjAwODcgMS4yMDE4NCA2LjUwNjk1QyAwLjY2MDMyOCA2LjAwNTIgMC4yNzg2MSA1LjM1MjY4IDAuMTA1MDE3IDQuNjMyMDJDIC0wLjA2ODU3NTcgMy45MTEzNSAtMC4wMjYyMzYxIDMuMTU0OTQgMC4yMjY2NzUgMi40NTg1NkMgMC40Nzk1ODcgMS43NjIxNyAwLjkzMTY5NyAxLjE1NzEzIDEuNTI1NzYgMC43MjAwMzNDIDIuMTE5ODMgMC4yODI5MzUgMi44MjkxNCAwLjAzMzQzOTUgMy41NjM4OSAwLjAwMzEzMzQ0QyA0LjU0NjY3IC0wLjAzNzQwMzMgNS41MDUyOSAwLjMxNjcwNiA2LjIyOTYxIDAuOTg3ODM1QyA2Ljk1MzkzIDEuNjU4OTYgNy4zODQ4NCAyLjU5MjM1IDcuNDI3ODkgMy41ODMzOEwgNy40Mjc4OSAzLjU4MzM4WiIvPgogICAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxNjM4LjM2IDIyODYuMDYpIiBkPSJNIDIuMjc0NzEgNC4zOTYyOUMgMS44NDM2MyA0LjQxNTA4IDEuNDE2NzEgNC4zMDQ0NSAxLjA0Nzk5IDQuMDc4NDNDIDAuNjc5MjY4IDMuODUyNCAwLjM4NTMyOCAzLjUyMTE0IDAuMjAzMzcxIDMuMTI2NTZDIDAuMDIxNDEzNiAyLjczMTk4IC0wLjA0MDM3OTggMi4yOTE4MyAwLjAyNTgxMTYgMS44NjE4MUMgMC4wOTIwMDMxIDEuNDMxOCAwLjI4MzIwNCAxLjAzMTI2IDAuNTc1MjEzIDAuNzEwODgzQyAwLjg2NzIyMiAwLjM5MDUxIDEuMjQ2OTEgMC4xNjQ3MDggMS42NjYyMiAwLjA2MjA1OTJDIDIuMDg1NTMgLTAuMDQwNTg5NyAyLjUyNTYxIC0wLjAxNTQ3MTQgMi45MzA3NiAwLjEzNDIzNUMgMy4zMzU5MSAwLjI4Mzk0MSAzLjY4NzkyIDAuNTUxNTA1IDMuOTQyMjIgMC45MDMwNkMgNC4xOTY1MiAxLjI1NDYyIDQuMzQxNjkgMS42NzQzNiA0LjM1OTM1IDIuMTA5MTZDIDQuMzgyOTkgMi42OTEwNyA0LjE3Njc4IDMuMjU4NjkgMy43ODU5NyAzLjY4NzQ2QyAzLjM5NTE2IDQuMTE2MjQgMi44NTE2NiA0LjM3MTE2IDIuMjc0NzEgNC4zOTYyOUwgMi4yNzQ3MSA0LjM5NjI5WiIvPgogICAgPC9nPgogIDwvZz4+Cjwvc3ZnPgo=);
  --jp-icon-jupyterlab-wordmark: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMDAiIHZpZXdCb3g9IjAgMCAxODYwLjggNDc1Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjIiIGZpbGw9IiM0RTRFNEUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDQ4MC4xMzY0MDEsIDY0LjI3MTQ5MykiPgogICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMC4wMDAwMDAsIDU4Ljg3NTU2NikiPgogICAgICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgwLjA4NzYwMywgMC4xNDAyOTQpIj4KICAgICAgICA8cGF0aCBkPSJNLTQyNi45LDE2OS44YzAsNDguNy0zLjcsNjQuNy0xMy42LDc2LjRjLTEwLjgsMTAtMjUsMTUuNS0zOS43LDE1LjVsMy43LDI5IGMyMi44LDAuMyw0NC44LTcuOSw2MS45LTIzLjFjMTcuOC0xOC41LDI0LTQ0LjEsMjQtODMuM1YwSC00Mjd2MTcwLjFMLTQyNi45LDE2OS44TC00MjYuOSwxNjkuOHoiLz4KICAgICAgPC9nPgogICAgPC9nPgogICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMTU1LjA0NTI5NiwgNTYuODM3MTA0KSI+CiAgICAgIDxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEuNTYyNDUzLCAxLjc5OTg0MikiPgogICAgICAgIDxwYXRoIGQ9Ik0tMzEyLDE0OGMwLDIxLDAsMzkuNSwxLjcsNTUuNGgtMzEuOGwtMi4xLTMzLjNoLTAuOGMtNi43LDExLjYtMTYuNCwyMS4zLTI4LDI3LjkgYy0xMS42LDYuNi0yNC44LDEwLTM4LjIsOS44Yy0zMS40LDAtNjktMTcuNy02OS04OVYwaDM2LjR2MTEyLjdjMCwzOC43LDExLjYsNjQuNyw0NC42LDY0LjdjMTAuMy0wLjIsMjAuNC0zLjUsMjguOS05LjQgYzguNS01LjksMTUuMS0xNC4zLDE4LjktMjMuOWMyLjItNi4xLDMuMy0xMi41LDMuMy0xOC45VjAuMmgzNi40VjE0OEgtMzEyTC0zMTIsMTQ4eiIvPgogICAgICA8L2c+CiAgICA8L2c+CiAgICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgzOTAuMDEzMzIyLCA1My40Nzk2MzgpIj4KICAgICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMS43MDY0NTgsIDAuMjMxNDI1KSI+CiAgICAgICAgPHBhdGggZD0iTS00NzguNiw3MS40YzAtMjYtMC44LTQ3LTEuNy02Ni43aDMyLjdsMS43LDM0LjhoMC44YzcuMS0xMi41LDE3LjUtMjIuOCwzMC4xLTI5LjcgYzEyLjUtNywyNi43LTEwLjMsNDEtOS44YzQ4LjMsMCw4NC43LDQxLjcsODQuNywxMDMuM2MwLDczLjEtNDMuNywxMDkuMi05MSwxMDkuMmMtMTIuMSwwLjUtMjQuMi0yLjItMzUtNy44IGMtMTAuOC01LjYtMTkuOS0xMy45LTI2LjYtMjQuMmgtMC44VjI5MWgtMzZ2LTIyMEwtNDc4LjYsNzEuNEwtNDc4LjYsNzEuNHogTS00NDIuNiwxMjUuNmMwLjEsNS4xLDAuNiwxMC4xLDEuNywxNS4xIGMzLDEyLjMsOS45LDIzLjMsMTkuOCwzMS4xYzkuOSw3LjgsMjIuMSwxMi4xLDM0LjcsMTIuMWMzOC41LDAsNjAuNy0zMS45LDYwLjctNzguNWMwLTQwLjctMjEuMS03NS42LTU5LjUtNzUuNiBjLTEyLjksMC40LTI1LjMsNS4xLTM1LjMsMTMuNGMtOS45LDguMy0xNi45LDE5LjctMTkuNiwzMi40Yy0xLjUsNC45LTIuMywxMC0yLjUsMTUuMVYxMjUuNkwtNDQyLjYsMTI1LjZMLTQ0Mi42LDEyNS42eiIvPgogICAgICA8L2c+CiAgICA8L2c+CiAgICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSg2MDYuNzQwNzI2LCA1Ni44MzcxMDQpIj4KICAgICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMC43NTEyMjYsIDEuOTg5Mjk5KSI+CiAgICAgICAgPHBhdGggZD0iTS00NDAuOCwwbDQzLjcsMTIwLjFjNC41LDEzLjQsOS41LDI5LjQsMTIuOCw0MS43aDAuOGMzLjctMTIuMiw3LjktMjcuNywxMi44LTQyLjQgbDM5LjctMTE5LjJoMzguNUwtMzQ2LjksMTQ1Yy0yNiw2OS43LTQzLjcsMTA1LjQtNjguNiwxMjcuMmMtMTIuNSwxMS43LTI3LjksMjAtNDQuNiwyMy45bC05LjEtMzEuMSBjMTEuNy0zLjksMjIuNS0xMC4xLDMxLjgtMTguMWMxMy4yLTExLjEsMjMuNy0yNS4yLDMwLjYtNDEuMmMxLjUtMi44LDIuNS01LjcsMi45LTguOGMtMC4zLTMuMy0xLjItNi42LTIuNS05LjdMLTQ4MC4yLDAuMSBoMzkuN0wtNDQwLjgsMEwtNDQwLjgsMHoiLz4KICAgICAgPC9nPgogICAgPC9nPgogICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoODIyLjc0ODEwNCwgMC4wMDAwMDApIj4KICAgICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMS40NjQwNTAsIDAuMzc4OTE0KSI+CiAgICAgICAgPHBhdGggZD0iTS00MTMuNywwdjU4LjNoNTJ2MjguMmgtNTJWMTk2YzAsMjUsNywzOS41LDI3LjMsMzkuNWM3LjEsMC4xLDE0LjItMC43LDIxLjEtMi41IGwxLjcsMjcuN2MtMTAuMywzLjctMjEuMyw1LjQtMzIuMiw1Yy03LjMsMC40LTE0LjYtMC43LTIxLjMtMy40Yy02LjgtMi43LTEyLjktNi44LTE3LjktMTIuMWMtMTAuMy0xMC45LTE0LjEtMjktMTQuMS01Mi45IFY4Ni41aC0zMVY1OC4zaDMxVjkuNkwtNDEzLjcsMEwtNDEzLjcsMHoiLz4KICAgICAgPC9nPgogICAgPC9nPgogICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoOTc0LjQzMzI4NiwgNTMuNDc5NjM4KSI+CiAgICAgIDxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKDAuOTkwMDM0LCAwLjYxMDMzOSkiPgogICAgICAgIDxwYXRoIGQ9Ik0tNDQ1LjgsMTEzYzAuOCw1MCwzMi4yLDcwLjYsNjguNiw3MC42YzE5LDAuNiwzNy45LTMsNTUuMy0xMC41bDYuMiwyNi40IGMtMjAuOSw4LjktNDMuNSwxMy4xLTY2LjIsMTIuNmMtNjEuNSwwLTk4LjMtNDEuMi05OC4zLTEwMi41Qy00ODAuMiw0OC4yLTQ0NC43LDAtMzg2LjUsMGM2NS4yLDAsODIuNyw1OC4zLDgyLjcsOTUuNyBjLTAuMSw1LjgtMC41LDExLjUtMS4yLDE3LjJoLTE0MC42SC00NDUuOEwtNDQ1LjgsMTEzeiBNLTMzOS4yLDg2LjZjMC40LTIzLjUtOS41LTYwLjEtNTAuNC02MC4xIGMtMzYuOCwwLTUyLjgsMzQuNC01NS43LDYwLjFILTMzOS4yTC0zMzkuMiw4Ni42TC0zMzkuMiw4Ni42eiIvPgogICAgICA8L2c+CiAgICA8L2c+CiAgICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxMjAxLjk2MTA1OCwgNTMuNDc5NjM4KSI+CiAgICAgIDxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEuMTc5NjQwLCAwLjcwNTA2OCkiPgogICAgICAgIDxwYXRoIGQ9Ik0tNDc4LjYsNjhjMC0yMy45LTAuNC00NC41LTEuNy02My40aDMxLjhsMS4yLDM5LjloMS43YzkuMS0yNy4zLDMxLTQ0LjUsNTUuMy00NC41IGMzLjUtMC4xLDcsMC40LDEwLjMsMS4ydjM0LjhjLTQuMS0wLjktOC4yLTEuMy0xMi40LTEuMmMtMjUuNiwwLTQzLjcsMTkuNy00OC43LDQ3LjRjLTEsNS43LTEuNiwxMS41LTEuNywxNy4ydjEwOC4zaC0zNlY2OCBMLTQ3OC42LDY4eiIvPgogICAgICA8L2c+CiAgICA8L2c+CiAgPC9nPgoKICA8ZyBjbGFzcz0ianAtaWNvbi13YXJuMCIgZmlsbD0iI0YzNzcyNiI+CiAgICA8cGF0aCBkPSJNMTM1Mi4zLDMyNi4yaDM3VjI4aC0zN1YzMjYuMnogTTE2MDQuOCwzMjYuMmMtMi41LTEzLjktMy40LTMxLjEtMy40LTQ4Ljd2LTc2IGMwLTQwLjctMTUuMS04My4xLTc3LjMtODMuMWMtMjUuNiwwLTUwLDcuMS02Ni44LDE4LjFsOC40LDI0LjRjMTQuMy05LjIsMzQtMTUuMSw1My0xNS4xYzQxLjYsMCw0Ni4yLDMwLjIsNDYuMiw0N3Y0LjIgYy03OC42LTAuNC0xMjIuMywyNi41LTEyMi4zLDc1LjZjMCwyOS40LDIxLDU4LjQsNjIuMiw1OC40YzI5LDAsNTAuOS0xNC4zLDYyLjItMzAuMmgxLjNsMi45LDI1LjZIMTYwNC44eiBNMTU2NS43LDI1Ny43IGMwLDMuOC0wLjgsOC0yLjEsMTEuOGMtNS45LDE3LjItMjIuNywzNC00OS4yLDM0Yy0xOC45LDAtMzQuOS0xMS4zLTM0LjktMzUuM2MwLTM5LjUsNDUuOC00Ni42LDg2LjItNDUuOFYyNTcuN3ogTTE2OTguNSwzMjYuMiBsMS43LTMzLjZoMS4zYzE1LjEsMjYuOSwzOC43LDM4LjIsNjguMSwzOC4yYzQ1LjQsMCw5MS4yLTM2LjEsOTEuMi0xMDguOGMwLjQtNjEuNy0zNS4zLTEwMy43LTg1LjctMTAzLjcgYy0zMi44LDAtNTYuMywxNC43LTY5LjMsMzcuNGgtMC44VjI4aC0zNi42djI0NS43YzAsMTguMS0wLjgsMzguNi0xLjcsNTIuNUgxNjk4LjV6IE0xNzA0LjgsMjA4LjJjMC01LjksMS4zLTEwLjksMi4xLTE1LjEgYzcuNi0yOC4xLDMxLjEtNDUuNCw1Ni4zLTQ1LjRjMzkuNSwwLDYwLjUsMzQuOSw2MC41LDc1LjZjMCw0Ni42LTIzLjEsNzguMS02MS44LDc4LjFjLTI2LjksMC00OC4zLTE3LjYtNTUuNS00My4zIGMtMC44LTQuMi0xLjctOC44LTEuNy0xMy40VjIwOC4yeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-kernel: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiIgZmlsbD0iIzYxNjE2MSIgZD0iTTE1IDlIOXY2aDZWOXptLTIgNGgtMnYtMmgydjJ6bTgtMlY5aC0yVjdjMC0xLjEtLjktMi0yLTJoLTJWM2gtMnYyaC0yVjNIOXYySDdjLTEuMSAwLTIgLjktMiAydjJIM3YyaDJ2MkgzdjJoMnYyYzAgMS4xLjkgMiAyIDJoMnYyaDJ2LTJoMnYyaDJ2LTJoMmMxLjEgMCAyLS45IDItMnYtMmgydi0yaC0ydi0yaDJ6bS00IDZIN1Y3aDEwdjEweiIvPgo8L3N2Zz4K);
  --jp-icon-keyboard: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMjAgNUg0Yy0xLjEgMC0xLjk5LjktMS45OSAyTDIgMTdjMCAxLjEuOSAyIDIgMmgxNmMxLjEgMCAyLS45IDItMlY3YzAtMS4xLS45LTItMi0yem0tOSAzaDJ2MmgtMlY4em0wIDNoMnYyaC0ydi0yek04IDhoMnYySDhWOHptMCAzaDJ2Mkg4di0yem0tMSAySDV2LTJoMnYyem0wLTNINVY4aDJ2MnptOSA3SDh2LTJoOHYyem0wLTRoLTJ2LTJoMnYyem0wLTNoLTJWOGgydjJ6bTMgM2gtMnYtMmgydjJ6bTAtM2gtMlY4aDJ2MnoiLz4KPC9zdmc+Cg==);
  --jp-icon-launch: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMzIgMzIiIHdpZHRoPSIzMiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxwYXRoIGQ9Ik0yNiwyOEg2YTIuMDAyNywyLjAwMjcsMCwwLDEtMi0yVjZBMi4wMDI3LDIuMDAyNywwLDAsMSw2LDRIMTZWNkg2VjI2SDI2VjE2aDJWMjZBMi4wMDI3LDIuMDAyNywwLDAsMSwyNiwyOFoiLz4KICAgIDxwb2x5Z29uIHBvaW50cz0iMjAgMiAyMCA0IDI2LjU4NiA0IDE4IDEyLjU4NiAxOS40MTQgMTQgMjggNS40MTQgMjggMTIgMzAgMTIgMzAgMiAyMCAyIi8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-launcher: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMTkgMTlINVY1aDdWM0g1YTIgMiAwIDAwLTIgMnYxNGEyIDIgMCAwMDIgMmgxNGMxLjEgMCAyLS45IDItMnYtN2gtMnY3ek0xNCAzdjJoMy41OWwtOS44MyA5LjgzIDEuNDEgMS40MUwxOSA2LjQxVjEwaDJWM2gtN3oiLz4KPC9zdmc+Cg==);
  --jp-icon-line-form: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxwYXRoIGZpbGw9IndoaXRlIiBkPSJNNS44OCA0LjEyTDEzLjc2IDEybC03Ljg4IDcuODhMOCAyMmwxMC0xMEw4IDJ6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-link: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTMuOSAxMmMwLTEuNzEgMS4zOS0zLjEgMy4xLTMuMWg0VjdIN2MtMi43NiAwLTUgMi4yNC01IDVzMi4yNCA1IDUgNWg0di0xLjlIN2MtMS43MSAwLTMuMS0xLjM5LTMuMS0zLjF6TTggMTNoOHYtMkg4djJ6bTktNmgtNHYxLjloNGMxLjcxIDAgMy4xIDEuMzkgMy4xIDMuMXMtMS4zOSAzLjEtMy4xIDMuMWgtNFYxN2g0YzIuNzYgMCA1LTIuMjQgNS01cy0yLjI0LTUtNS01eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-list: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiM2MTYxNjEiIGQ9Ik0xOSA1djE0SDVWNWgxNG0xLjEtMkgzLjljLS41IDAtLjkuNC0uOS45djE2LjJjMCAuNC40LjkuOS45aDE2LjJjLjQgMCAuOS0uNS45LS45VjMuOWMwLS41LS41LS45LS45LS45ek0xMSA3aDZ2MmgtNlY3em0wIDRoNnYyaC02di0yem0wIDRoNnYyaC02ek03IDdoMnYySDd6bTAgNGgydjJIN3ptMCA0aDJ2Mkg3eiIvPgo8L3N2Zz4K);
  --jp-icon-markdown: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1jb250cmFzdDAganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjN0IxRkEyIiBkPSJNNSAxNC45aDEybC02LjEgNnptOS40LTYuOGMwLTEuMy0uMS0yLjktLjEtNC41LS40IDEuNC0uOSAyLjktMS4zIDQuM2wtMS4zIDQuM2gtMkw4LjUgNy45Yy0uNC0xLjMtLjctMi45LTEtNC4zLS4xIDEuNi0uMSAzLjItLjIgNC42TDcgMTIuNEg0LjhsLjctMTFoMy4zTDEwIDVjLjQgMS4yLjcgMi43IDEgMy45LjMtMS4yLjctMi42IDEtMy45bDEuMi0zLjdoMy4zbC42IDExaC0yLjRsLS4zLTQuMnoiLz4KPC9zdmc+Cg==);
  --jp-icon-move-down: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTQiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxNCAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggY2xhc3M9ImpwLWljb24zIiBkPSJNMTIuNDcxIDcuNTI4OTlDMTIuNzYzMiA3LjIzNjg0IDEyLjc2MzIgNi43NjMxNiAxMi40NzEgNi40NzEwMVY2LjQ3MTAxQzEyLjE3OSA2LjE3OTA1IDExLjcwNTcgNi4xNzg4NCAxMS40MTM1IDYuNDcwNTRMNy43NSAxMC4xMjc1VjEuNzVDNy43NSAxLjMzNTc5IDcuNDE0MjEgMSA3IDFWMUM2LjU4NTc5IDEgNi4yNSAxLjMzNTc5IDYuMjUgMS43NVYxMC4xMjc1TDIuNTk3MjYgNi40NjgyMkMyLjMwMzM4IDYuMTczODEgMS44MjY0MSA2LjE3MzU5IDEuNTMyMjYgNi40Njc3NFY2LjQ2Nzc0QzEuMjM4MyA2Ljc2MTcgMS4yMzgzIDcuMjM4MyAxLjUzMjI2IDcuNTMyMjZMNi4yOTI4OSAxMi4yOTI5QzYuNjgzNDIgMTIuNjgzNCA3LjMxNjU4IDEyLjY4MzQgNy43MDcxMSAxMi4yOTI5TDEyLjQ3MSA3LjUyODk5WiIgZmlsbD0iIzYxNjE2MSIvPgo8L3N2Zz4K);
  --jp-icon-move-up: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTQiIGhlaWdodD0iMTQiIHZpZXdCb3g9IjAgMCAxNCAxNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggY2xhc3M9ImpwLWljb24zIiBkPSJNMS41Mjg5OSA2LjQ3MTAxQzEuMjM2ODQgNi43NjMxNiAxLjIzNjg0IDcuMjM2ODQgMS41Mjg5OSA3LjUyODk5VjcuNTI4OTlDMS44MjA5NSA3LjgyMDk1IDIuMjk0MjYgNy44MjExNiAyLjU4NjQ5IDcuNTI5NDZMNi4yNSAzLjg3MjVWMTIuMjVDNi4yNSAxMi42NjQyIDYuNTg1NzkgMTMgNyAxM1YxM0M3LjQxNDIxIDEzIDcuNzUgMTIuNjY0MiA3Ljc1IDEyLjI1VjMuODcyNUwxMS40MDI3IDcuNTMxNzhDMTEuNjk2NiA3LjgyNjE5IDEyLjE3MzYgNy44MjY0MSAxMi40Njc3IDcuNTMyMjZWNy41MzIyNkMxMi43NjE3IDcuMjM4MyAxMi43NjE3IDYuNzYxNyAxMi40Njc3IDYuNDY3NzRMNy43MDcxMSAxLjcwNzExQzcuMzE2NTggMS4zMTY1OCA2LjY4MzQyIDEuMzE2NTggNi4yOTI4OSAxLjcwNzExTDEuNTI4OTkgNi40NzEwMVoiIGZpbGw9IiM2MTYxNjEiLz4KPC9zdmc+Cg==);
  --jp-icon-new-folder: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTIwIDZoLThsLTItMkg0Yy0xLjExIDAtMS45OS44OS0xLjk5IDJMMiAxOGMwIDEuMTEuODkgMiAyIDJoMTZjMS4xMSAwIDItLjg5IDItMlY4YzAtMS4xMS0uODktMi0yLTJ6bS0xIDhoLTN2M2gtMnYtM2gtM3YtMmgzVjloMnYzaDN2MnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-not-trusted: url(data:image/svg+xml;base64,PHN2ZyBmaWxsPSJub25lIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI1IDI1Ij4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiIgc3Ryb2tlPSIjMzMzMzMzIiBzdHJva2Utd2lkdGg9IjIiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDMgMykiIGQ9Ik0xLjg2MDk0IDExLjQ0MDlDMC44MjY0NDggOC43NzAyNyAwLjg2Mzc3OSA2LjA1NzY0IDEuMjQ5MDcgNC4xOTkzMkMyLjQ4MjA2IDMuOTMzNDcgNC4wODA2OCAzLjQwMzQ3IDUuNjAxMDIgMi44NDQ5QzcuMjM1NDkgMi4yNDQ0IDguODU2NjYgMS41ODE1IDkuOTg3NiAxLjA5NTM5QzExLjA1OTcgMS41ODM0MSAxMi42MDk0IDIuMjQ0NCAxNC4yMTggMi44NDMzOUMxNS43NTAzIDMuNDEzOTQgMTcuMzk5NSAzLjk1MjU4IDE4Ljc1MzkgNC4yMTM4NUMxOS4xMzY0IDYuMDcxNzcgMTkuMTcwOSA4Ljc3NzIyIDE4LjEzOSAxMS40NDA5QzE3LjAzMDMgMTQuMzAzMiAxNC42NjY4IDE3LjE4NDQgOS45OTk5OSAxOC45MzU0QzUuMzMzMTkgMTcuMTg0NCAyLjk2OTY4IDE0LjMwMzIgMS44NjA5NCAxMS40NDA5WiIvPgogICAgPHBhdGggY2xhc3M9ImpwLWljb24yIiBzdHJva2U9IiMzMzMzMzMiIHN0cm9rZS13aWR0aD0iMiIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoOS4zMTU5MiA5LjMyMDMxKSIgZD0iTTcuMzY4NDIgMEwwIDcuMzY0NzkiLz4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiIgc3Ryb2tlPSIjMzMzMzMzIiBzdHJva2Utd2lkdGg9IjIiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDkuMzE1OTIgMTYuNjgzNikgc2NhbGUoMSAtMSkiIGQ9Ik03LjM2ODQyIDBMMCA3LjM2NDc5Ii8+Cjwvc3ZnPgo=);
  --jp-icon-notebook: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8ZyBjbGFzcz0ianAtbm90ZWJvb2staWNvbi1jb2xvciBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiNFRjZDMDAiPgogICAgPHBhdGggZD0iTTE4LjcgMy4zdjE1LjRIMy4zVjMuM2gxNS40bTEuNS0xLjVIMS44djE4LjNoMTguM2wuMS0xOC4zeiIvPgogICAgPHBhdGggZD0iTTE2LjUgMTYuNWwtNS40LTQuMy01LjYgNC4zdi0xMWgxMXoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-numbering: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjIiIGhlaWdodD0iMjIiIHZpZXdCb3g9IjAgMCAyOCAyOCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CgkJPHBhdGggZD0iTTQgMTlINlYxOS41SDVWMjAuNUg2VjIxSDRWMjJIN1YxOEg0VjE5Wk01IDEwSDZWNkg0VjdINVYxMFpNNCAxM0g1LjhMNCAxNS4xVjE2SDdWMTVINS4yTDcgMTIuOVYxMkg0VjEzWk05IDdWOUgyM1Y3SDlaTTkgMjFIMjNWMTlIOVYyMVpNOSAxNUgyM1YxM0g5VjE1WiIvPgoJPC9nPgo8L3N2Zz4K);
  --jp-icon-offline-bolt: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjE2Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEyIDIuMDJjLTUuNTEgMC05Ljk4IDQuNDctOS45OCA5Ljk4czQuNDcgOS45OCA5Ljk4IDkuOTggOS45OC00LjQ3IDkuOTgtOS45OFMxNy41MSAyLjAyIDEyIDIuMDJ6TTExLjQ4IDIwdi02LjI2SDhMMTMgNHY2LjI2aDMuMzVMMTEuNDggMjB6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-palette: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTE4IDEzVjIwSDRWNkg5LjAyQzkuMDcgNS4yOSA5LjI0IDQuNjIgOS41IDRINEMyLjkgNCAyIDQuOSAyIDZWMjBDMiAyMS4xIDIuOSAyMiA0IDIySDE4QzE5LjEgMjIgMjAgMjEuMSAyMCAyMFYxNUwxOCAxM1pNMTkuMyA4Ljg5QzE5Ljc0IDguMTkgMjAgNy4zOCAyMCA2LjVDMjAgNC4wMSAxNy45OSAyIDE1LjUgMkMxMy4wMSAyIDExIDQuMDEgMTEgNi41QzExIDguOTkgMTMuMDEgMTEgMTUuNDkgMTFDMTYuMzcgMTEgMTcuMTkgMTAuNzQgMTcuODggMTAuM0wyMSAxMy40MkwyMi40MiAxMkwxOS4zIDguODlaTTE1LjUgOUMxNC4xMiA5IDEzIDcuODggMTMgNi41QzEzIDUuMTIgMTQuMTIgNCAxNS41IDRDMTYuODggNCAxOCA1LjEyIDE4IDYuNUMxOCA3Ljg4IDE2Ljg4IDkgMTUuNSA5WiIvPgogICAgPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBjbGlwLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik00IDZIOS4wMTg5NEM5LjAwNjM5IDYuMTY1MDIgOSA2LjMzMTc2IDkgNi41QzkgOC44MTU3NyAxMC4yMTEgMTAuODQ4NyAxMi4wMzQzIDEySDlWMTRIMTZWMTIuOTgxMUMxNi41NzAzIDEyLjkzNzcgMTcuMTIgMTIuODIwNyAxNy42Mzk2IDEyLjYzOTZMMTggMTNWMjBINFY2Wk04IDhINlYxMEg4VjhaTTYgMTJIOFYxNEg2VjEyWk04IDE2SDZWMThIOFYxNlpNOSAxNkgxNlYxOEg5VjE2WiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-paste: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTE5IDJoLTQuMThDMTQuNC44NCAxMy4zIDAgMTIgMGMtMS4zIDAtMi40Ljg0LTIuODIgMkg1Yy0xLjEgMC0yIC45LTIgMnYxNmMwIDEuMS45IDIgMiAyaDE0YzEuMSAwIDItLjkgMi0yVjRjMC0xLjEtLjktMi0yLTJ6bS03IDBjLjU1IDAgMSAuNDUgMSAxcy0uNDUgMS0xIDEtMS0uNDUtMS0xIC40NS0xIDEtMXptNyAxOEg1VjRoMnYzaDEwVjRoMnYxNnoiLz4KICAgIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-pdf: url(data:image/svg+xml;base64,PHN2ZwogICB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyMiAyMiIgd2lkdGg9IjE2Ij4KICAgIDxwYXRoIHRyYW5zZm9ybT0icm90YXRlKDQ1KSIgY2xhc3M9ImpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iI0ZGMkEyQSIKICAgICAgIGQ9Im0gMjIuMzQ0MzY5LC0zLjAxNjM2NDIgaCA1LjYzODYwNCB2IDEuNTc5MjQzMyBoIC0zLjU0OTIyNyB2IDEuNTA4NjkyOTkgaCAzLjMzNzU3NiBWIDEuNjUwODE1NCBoIC0zLjMzNzU3NiB2IDMuNDM1MjYxMyBoIC0yLjA4OTM3NyB6IG0gLTcuMTM2NDQ0LDEuNTc5MjQzMyB2IDQuOTQzOTU0MyBoIDAuNzQ4OTIgcSAxLjI4MDc2MSwwIDEuOTUzNzAzLC0wLjYzNDk1MzUgMC42NzgzNjksLTAuNjM0OTUzNSAwLjY3ODM2OSwtMS44NDUxNjQxIDAsLTEuMjA0NzgzNTUgLTAuNjcyOTQyLC0xLjgzNDMxMDExIC0wLjY3Mjk0MiwtMC42Mjk1MjY1OSAtMS45NTkxMywtMC42Mjk1MjY1OSB6IG0gLTIuMDg5Mzc3LC0xLjU3OTI0MzMgaCAyLjIwMzM0MyBxIDEuODQ1MTY0LDAgMi43NDYwMzksMC4yNjU5MjA3IDAuOTA2MzAxLDAuMjYwNDkzNyAxLjU1MjEwOCwwLjg5MDAyMDMgMC41Njk4MywwLjU0ODEyMjMgMC44NDY2MDUsMS4yNjQ0ODAwNiAwLjI3Njc3NCwwLjcxNjM1NzgxIDAuMjc2Nzc0LDEuNjIyNjU4OTQgMCwwLjkxNzE1NTEgLTAuMjc2Nzc0LDEuNjM4OTM5OSAtMC4yNzY3NzUsMC43MTYzNTc4IC0wLjg0NjYwNSwxLjI2NDQ4IC0wLjY1MTIzNCwwLjYyOTUyNjYgLTEuNTYyOTYyLDAuODk1NDQ3MyAtMC45MTE3MjgsMC4yNjA0OTM3IC0yLjczNTE4NSwwLjI2MDQ5MzcgaCAtMi4yMDMzNDMgeiBtIC04LjE0NTg1NjUsMCBoIDMuNDY3ODIzIHEgMS41NDY2ODE2LDAgMi4zNzE1Nzg1LDAuNjg5MjIzIDAuODMwMzI0LDAuNjgzNzk2MSAwLjgzMDMyNCwxLjk1MzcwMzE0IDAsMS4yNzUzMzM5NyAtMC44MzAzMjQsMS45NjQ1NTcwNiBRIDkuOTg3MTk2MSwyLjI3NDkxNSA4LjQ0MDUxNDUsMi4yNzQ5MTUgSCA3LjA2MjA2ODQgViA1LjA4NjA3NjcgSCA0Ljk3MjY5MTUgWiBtIDIuMDg5Mzc2OSwxLjUxNDExOTkgdiAyLjI2MzAzOTQzIGggMS4xNTU5NDEgcSAwLjYwNzgxODgsMCAwLjkzODg2MjksLTAuMjkzMDU1NDcgMC4zMzEwNDQxLC0wLjI5ODQ4MjQxIDAuMzMxMDQ0MSwtMC44NDExNzc3MiAwLC0wLjU0MjY5NTMxIC0wLjMzMTA0NDEsLTAuODM1NzUwNzQgLTAuMzMxMDQ0MSwtMC4yOTMwNTU1IC0wLjkzODg2MjksLTAuMjkzMDU1NSB6IgovPgo8L3N2Zz4K);
  --jp-icon-python: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iLTEwIC0xMCAxMzEuMTYxMzYxNjk0MzM1OTQgMTMyLjM4ODk5OTkzODk2NDg0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjMzA2OTk4IiBkPSJNIDU0LjkxODc4NSw5LjE5Mjc0MjFlLTQgQyA1MC4zMzUxMzIsMC4wMjIyMTcyNyA0NS45NTc4NDYsMC40MTMxMzY5NyA0Mi4xMDYyODUsMS4wOTQ2NjkzIDMwLjc2MDA2OSwzLjA5OTE3MzEgMjguNzAwMDM2LDcuMjk0NzcxNCAyOC43MDAwMzUsMTUuMDMyMTY5IHYgMTAuMjE4NzUgaCAyNi44MTI1IHYgMy40MDYyNSBoIC0yNi44MTI1IC0xMC4wNjI1IGMgLTcuNzkyNDU5LDAgLTE0LjYxNTc1ODgsNC42ODM3MTcgLTE2Ljc0OTk5OTgsMTMuNTkzNzUgLTIuNDYxODE5OTgsMTAuMjEyOTY2IC0yLjU3MTAxNTA4LDE2LjU4NjAyMyAwLDI3LjI1IDEuOTA1OTI4Myw3LjkzNzg1MiA2LjQ1NzU0MzIsMTMuNTkzNzQ4IDE0LjI0OTk5OTgsMTMuNTkzNzUgaCA5LjIxODc1IHYgLTEyLjI1IGMgMCwtOC44NDk5MDIgNy42NTcxNDQsLTE2LjY1NjI0OCAxNi43NSwtMTYuNjU2MjUgaCAyNi43ODEyNSBjIDcuNDU0OTUxLDAgMTMuNDA2MjUzLC02LjEzODE2NCAxMy40MDYyNSwtMTMuNjI1IHYgLTI1LjUzMTI1IGMgMCwtNy4yNjYzMzg2IC02LjEyOTk4LC0xMi43MjQ3NzcxIC0xMy40MDYyNSwtMTMuOTM3NDk5NyBDIDY0LjI4MTU0OCwwLjMyNzk0Mzk3IDU5LjUwMjQzOCwtMC4wMjAzNzkwMyA1NC45MTg3ODUsOS4xOTI3NDIxZS00IFogbSAtMTQuNSw4LjIxODc1MDEyNTc5IGMgMi43Njk1NDcsMCA1LjAzMTI1LDIuMjk4NjQ1NiA1LjAzMTI1LDUuMTI0OTk5NiAtMmUtNiwyLjgxNjMzNiAtMi4yNjE3MDMsNS4wOTM3NSAtNS4wMzEyNSw1LjA5Mzc1IC0yLjc3OTQ3NiwtMWUtNiAtNS4wMzEyNSwtMi4yNzc0MTUgLTUuMDMxMjUsLTUuMDkzNzUgLTEwZS03LC0yLjgyNjM1MyAyLjI1MTc3NCwtNS4xMjQ5OTk2IDUuMDMxMjUsLTUuMTI0OTk5NiB6Ii8+CiAgPHBhdGggY2xhc3M9ImpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iI2ZmZDQzYiIgZD0ibSA4NS42Mzc1MzUsMjguNjU3MTY5IHYgMTEuOTA2MjUgYyAwLDkuMjMwNzU1IC03LjgyNTg5NSwxNi45OTk5OTkgLTE2Ljc1LDE3IGggLTI2Ljc4MTI1IGMgLTcuMzM1ODMzLDAgLTEzLjQwNjI0OSw2LjI3ODQ4MyAtMTMuNDA2MjUsMTMuNjI1IHYgMjUuNTMxMjQ3IGMgMCw3LjI2NjM0NCA2LjMxODU4OCwxMS41NDAzMjQgMTMuNDA2MjUsMTMuNjI1MDA0IDguNDg3MzMxLDIuNDk1NjEgMTYuNjI2MjM3LDIuOTQ2NjMgMjYuNzgxMjUsMCA2Ljc1MDE1NSwtMS45NTQzOSAxMy40MDYyNTMsLTUuODg3NjEgMTMuNDA2MjUsLTEzLjYyNTAwNCBWIDg2LjUwMDkxOSBoIC0yNi43ODEyNSB2IC0zLjQwNjI1IGggMjYuNzgxMjUgMTMuNDA2MjU0IGMgNy43OTI0NjEsMCAxMC42OTYyNTEsLTUuNDM1NDA4IDEzLjQwNjI0MSwtMTMuNTkzNzUgMi43OTkzMywtOC4zOTg4ODYgMi42ODAyMiwtMTYuNDc1Nzc2IDAsLTI3LjI1IC0xLjkyNTc4LC03Ljc1NzQ0MSAtNS42MDM4NywtMTMuNTkzNzUgLTEzLjQwNjI0MSwtMTMuNTkzNzUgeiBtIC0xNS4wNjI1LDY0LjY1NjI1IGMgMi43Nzk0NzgsM2UtNiA1LjAzMTI1LDIuMjc3NDE3IDUuMDMxMjUsNS4wOTM3NDcgLTJlLTYsMi44MjYzNTQgLTIuMjUxNzc1LDUuMTI1MDA0IC01LjAzMTI1LDUuMTI1MDA0IC0yLjc2OTU1LDAgLTUuMDMxMjUsLTIuMjk4NjUgLTUuMDMxMjUsLTUuMTI1MDA0IDJlLTYsLTIuODE2MzMgMi4yNjE2OTcsLTUuMDkzNzQ3IDUuMDMxMjUsLTUuMDkzNzQ3IHoiLz4KPC9zdmc+Cg==);
  --jp-icon-r-kernel: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1jb250cmFzdDMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjMjE5NkYzIiBkPSJNNC40IDIuNWMxLjItLjEgMi45LS4zIDQuOS0uMyAyLjUgMCA0LjEuNCA1LjIgMS4zIDEgLjcgMS41IDEuOSAxLjUgMy41IDAgMi0xLjQgMy41LTIuOSA0LjEgMS4yLjQgMS43IDEuNiAyLjIgMyAuNiAxLjkgMSAzLjkgMS4zIDQuNmgtMy44Yy0uMy0uNC0uOC0xLjctMS4yLTMuN3MtMS4yLTIuNi0yLjYtMi42aC0uOXY2LjRINC40VjIuNXptMy43IDYuOWgxLjRjMS45IDAgMi45LS45IDIuOS0yLjNzLTEtMi4zLTIuOC0yLjNjLS43IDAtMS4zIDAtMS42LjJ2NC41aC4xdi0uMXoiLz4KPC9zdmc+Cg==);
  --jp-icon-react: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMTUwIDE1MCA1NDEuOSAyOTUuMyI+CiAgPGcgY2xhc3M9ImpwLWljb24tYnJhbmQyIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iIzYxREFGQiI+CiAgICA8cGF0aCBkPSJNNjY2LjMgMjk2LjVjMC0zMi41LTQwLjctNjMuMy0xMDMuMS04Mi40IDE0LjQtNjMuNiA4LTExNC4yLTIwLjItMTMwLjQtNi41LTMuOC0xNC4xLTUuNi0yMi40LTUuNnYyMi4zYzQuNiAwIDguMy45IDExLjQgMi42IDEzLjYgNy44IDE5LjUgMzcuNSAxNC45IDc1LjctMS4xIDkuNC0yLjkgMTkuMy01LjEgMjkuNC0xOS42LTQuOC00MS04LjUtNjMuNS0xMC45LTEzLjUtMTguNS0yNy41LTM1LjMtNDEuNi01MCAzMi42LTMwLjMgNjMuMi00Ni45IDg0LTQ2LjlWNzhjLTI3LjUgMC02My41IDE5LjYtOTkuOSA1My42LTM2LjQtMzMuOC03Mi40LTUzLjItOTkuOS01My4ydjIyLjNjMjAuNyAwIDUxLjQgMTYuNSA4NCA0Ni42LTE0IDE0LjctMjggMzEuNC00MS4zIDQ5LjktMjIuNiAyLjQtNDQgNi4xLTYzLjYgMTEtMi4zLTEwLTQtMTkuNy01LjItMjktNC43LTM4LjIgMS4xLTY3LjkgMTQuNi03NS44IDMtMS44IDYuOS0yLjYgMTEuNS0yLjZWNzguNWMtOC40IDAtMTYgMS44LTIyLjYgNS42LTI4LjEgMTYuMi0zNC40IDY2LjctMTkuOSAxMzAuMS02Mi4yIDE5LjItMTAyLjcgNDkuOS0xMDIuNyA4Mi4zIDAgMzIuNSA0MC43IDYzLjMgMTAzLjEgODIuNC0xNC40IDYzLjYtOCAxMTQuMiAyMC4yIDEzMC40IDYuNSAzLjggMTQuMSA1LjYgMjIuNSA1LjYgMjcuNSAwIDYzLjUtMTkuNiA5OS45LTUzLjYgMzYuNCAzMy44IDcyLjQgNTMuMiA5OS45IDUzLjIgOC40IDAgMTYtMS44IDIyLjYtNS42IDI4LjEtMTYuMiAzNC40LTY2LjcgMTkuOS0xMzAuMSA2Mi0xOS4xIDEwMi41LTQ5LjkgMTAyLjUtODIuM3ptLTEzMC4yLTY2LjdjLTMuNyAxMi45LTguMyAyNi4yLTEzLjUgMzkuNS00LjEtOC04LjQtMTYtMTMuMS0yNC00LjYtOC05LjUtMTUuOC0xNC40LTIzLjQgMTQuMiAyLjEgMjcuOSA0LjcgNDEgNy45em0tNDUuOCAxMDYuNWMtNy44IDEzLjUtMTUuOCAyNi4zLTI0LjEgMzguMi0xNC45IDEuMy0zMCAyLTQ1LjIgMi0xNS4xIDAtMzAuMi0uNy00NS0xLjktOC4zLTExLjktMTYuNC0yNC42LTI0LjItMzgtNy42LTEzLjEtMTQuNS0yNi40LTIwLjgtMzkuOCA2LjItMTMuNCAxMy4yLTI2LjggMjAuNy0zOS45IDcuOC0xMy41IDE1LjgtMjYuMyAyNC4xLTM4LjIgMTQuOS0xLjMgMzAtMiA0NS4yLTIgMTUuMSAwIDMwLjIuNyA0NSAxLjkgOC4zIDExLjkgMTYuNCAyNC42IDI0LjIgMzggNy42IDEzLjEgMTQuNSAyNi40IDIwLjggMzkuOC02LjMgMTMuNC0xMy4yIDI2LjgtMjAuNyAzOS45em0zMi4zLTEzYzUuNCAxMy40IDEwIDI2LjggMTMuOCAzOS44LTEzLjEgMy4yLTI2LjkgNS45LTQxLjIgOCA0LjktNy43IDkuOC0xNS42IDE0LjQtMjMuNyA0LjYtOCA4LjktMTYuMSAxMy0yNC4xek00MjEuMiA0MzBjLTkuMy05LjYtMTguNi0yMC4zLTI3LjgtMzIgOSAuNCAxOC4yLjcgMjcuNS43IDkuNCAwIDE4LjctLjIgMjcuOC0uNy05IDExLjctMTguMyAyMi40LTI3LjUgMzJ6bS03NC40LTU4LjljLTE0LjItMi4xLTI3LjktNC43LTQxLTcuOSAzLjctMTIuOSA4LjMtMjYuMiAxMy41LTM5LjUgNC4xIDggOC40IDE2IDEzLjEgMjQgNC43IDggOS41IDE1LjggMTQuNCAyMy40ek00MjAuNyAxNjNjOS4zIDkuNiAxOC42IDIwLjMgMjcuOCAzMi05LS40LTE4LjItLjctMjcuNS0uNy05LjQgMC0xOC43LjItMjcuOC43IDktMTEuNyAxOC4zLTIyLjQgMjcuNS0zMnptLTc0IDU4LjljLTQuOSA3LjctOS44IDE1LjYtMTQuNCAyMy43LTQuNiA4LTguOSAxNi0xMyAyNC01LjQtMTMuNC0xMC0yNi44LTEzLjgtMzkuOCAxMy4xLTMuMSAyNi45LTUuOCA0MS4yLTcuOXptLTkwLjUgMTI1LjJjLTM1LjQtMTUuMS01OC4zLTM0LjktNTguMy01MC42IDAtMTUuNyAyMi45LTM1LjYgNTguMy01MC42IDguNi0zLjcgMTgtNyAyNy43LTEwLjEgNS43IDE5LjYgMTMuMiA0MCAyMi41IDYwLjktOS4yIDIwLjgtMTYuNiA0MS4xLTIyLjIgNjAuNi05LjktMy4xLTE5LjMtNi41LTI4LTEwLjJ6TTMxMCA0OTBjLTEzLjYtNy44LTE5LjUtMzcuNS0xNC45LTc1LjcgMS4xLTkuNCAyLjktMTkuMyA1LjEtMjkuNCAxOS42IDQuOCA0MSA4LjUgNjMuNSAxMC45IDEzLjUgMTguNSAyNy41IDM1LjMgNDEuNiA1MC0zMi42IDMwLjMtNjMuMiA0Ni45LTg0IDQ2LjktNC41LS4xLTguMy0xLTExLjMtMi43em0yMzcuMi03Ni4yYzQuNyAzOC4yLTEuMSA2Ny45LTE0LjYgNzUuOC0zIDEuOC02LjkgMi42LTExLjUgMi42LTIwLjcgMC01MS40LTE2LjUtODQtNDYuNiAxNC0xNC43IDI4LTMxLjQgNDEuMy00OS45IDIyLjYtMi40IDQ0LTYuMSA2My42LTExIDIuMyAxMC4xIDQuMSAxOS44IDUuMiAyOS4xem0zOC41LTY2LjdjLTguNiAzLjctMTggNy0yNy43IDEwLjEtNS43LTE5LjYtMTMuMi00MC0yMi41LTYwLjkgOS4yLTIwLjggMTYuNi00MS4xIDIyLjItNjAuNiA5LjkgMy4xIDE5LjMgNi41IDI4LjEgMTAuMiAzNS40IDE1LjEgNTguMyAzNC45IDU4LjMgNTAuNi0uMSAxNS43LTIzIDM1LjYtNTguNCA1MC42ek0zMjAuOCA3OC40eiIvPgogICAgPGNpcmNsZSBjeD0iNDIwLjkiIGN5PSIyOTYuNSIgcj0iNDUuNyIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-redo: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjE2Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgICA8cGF0aCBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIi8+PHBhdGggZD0iTTE4LjQgMTAuNkMxNi41NSA4Ljk5IDE0LjE1IDggMTEuNSA4Yy00LjY1IDAtOC41OCAzLjAzLTkuOTYgNy4yMkwzLjkgMTZjMS4wNS0zLjE5IDQuMDUtNS41IDcuNi01LjUgMS45NSAwIDMuNzMuNzIgNS4xMiAxLjg4TDEzIDE2aDlWN2wtMy42IDMuNnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-refresh: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTkgMTMuNWMtMi40OSAwLTQuNS0yLjAxLTQuNS00LjVTNi41MSA0LjUgOSA0LjVjMS4yNCAwIDIuMzYuNTIgMy4xNyAxLjMzTDEwIDhoNVYzbC0xLjc2IDEuNzZDMTIuMTUgMy42OCAxMC42NiAzIDkgMyA1LjY5IDMgMy4wMSA1LjY5IDMuMDEgOVM1LjY5IDE1IDkgMTVjMi45NyAwIDUuNDMtMi4xNiA1LjktNWgtMS41MmMtLjQ2IDItMi4yNCAzLjUtNC4zOCAzLjV6Ii8+CiAgICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-regex: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwIDIwIj4KICA8ZyBjbGFzcz0ianAtaWNvbjIiIGZpbGw9IiM0MTQxNDEiPgogICAgPHJlY3QgeD0iMiIgeT0iMiIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2Ii8+CiAgPC9nPgoKICA8ZyBjbGFzcz0ianAtaWNvbi1hY2NlbnQyIiBmaWxsPSIjRkZGIj4KICAgIDxjaXJjbGUgY2xhc3M9InN0MiIgY3g9IjUuNSIgY3k9IjE0LjUiIHI9IjEuNSIvPgogICAgPHJlY3QgeD0iMTIiIHk9IjQiIGNsYXNzPSJzdDIiIHdpZHRoPSIxIiBoZWlnaHQ9IjgiLz4KICAgIDxyZWN0IHg9IjguNSIgeT0iNy41IiB0cmFuc2Zvcm09Im1hdHJpeCgwLjg2NiAtMC41IDAuNSAwLjg2NiAtMi4zMjU1IDcuMzIxOSkiIGNsYXNzPSJzdDIiIHdpZHRoPSI4IiBoZWlnaHQ9IjEiLz4KICAgIDxyZWN0IHg9IjEyIiB5PSI0IiB0cmFuc2Zvcm09Im1hdHJpeCgwLjUgLTAuODY2IDAuODY2IDAuNSAtMC42Nzc5IDE0LjgyNTIpIiBjbGFzcz0ic3QyIiB3aWR0aD0iMSIgaGVpZ2h0PSI4Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-run: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTggNXYxNGwxMS03eiIvPgogICAgPC9nPgo8L3N2Zz4K);
  --jp-icon-running: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDUxMiA1MTIiPgogIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICA8cGF0aCBkPSJNMjU2IDhDMTE5IDggOCAxMTkgOCAyNTZzMTExIDI0OCAyNDggMjQ4IDI0OC0xMTEgMjQ4LTI0OFMzOTMgOCAyNTYgOHptOTYgMzI4YzAgOC44LTcuMiAxNi0xNiAxNkgxNzZjLTguOCAwLTE2LTcuMi0xNi0xNlYxNzZjMC04LjggNy4yLTE2IDE2LTE2aDE2MGM4LjggMCAxNiA3LjIgMTYgMTZ2MTYweiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-save: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTE3IDNINWMtMS4xMSAwLTIgLjktMiAydjE0YzAgMS4xLjg5IDIgMiAyaDE0YzEuMSAwIDItLjkgMi0yVjdsLTQtNHptLTUgMTZjLTEuNjYgMC0zLTEuMzQtMy0zczEuMzQtMyAzLTMgMyAxLjM0IDMgMy0xLjM0IDMtMyAzem0zLTEwSDVWNWgxMHY0eiIvPgogICAgPC9nPgo8L3N2Zz4K);
  --jp-icon-search: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMTggMTgiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEyLjEsMTAuOWgtMC43bC0wLjItMC4yYzAuOC0wLjksMS4zLTIuMiwxLjMtMy41YzAtMy0yLjQtNS40LTUuNC01LjRTMS44LDQuMiwxLjgsNy4xczIuNCw1LjQsNS40LDUuNCBjMS4zLDAsMi41LTAuNSwzLjUtMS4zbDAuMiwwLjJ2MC43bDQuMSw0LjFsMS4yLTEuMkwxMi4xLDEwLjl6IE03LjEsMTAuOWMtMi4xLDAtMy43LTEuNy0zLjctMy43czEuNy0zLjcsMy43LTMuN3MzLjcsMS43LDMuNywzLjcgUzkuMiwxMC45LDcuMSwxMC45eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-settings: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMTkuNDMgMTIuOThjLjA0LS4zMi4wNy0uNjQuMDctLjk4cy0uMDMtLjY2LS4wNy0uOThsMi4xMS0xLjY1Yy4xOS0uMTUuMjQtLjQyLjEyLS42NGwtMi0zLjQ2Yy0uMTItLjIyLS4zOS0uMy0uNjEtLjIybC0yLjQ5IDFjLS41Mi0uNC0xLjA4LS43My0xLjY5LS45OGwtLjM4LTIuNjVBLjQ4OC40ODggMCAwMDE0IDJoLTRjLS4yNSAwLS40Ni4xOC0uNDkuNDJsLS4zOCAyLjY1Yy0uNjEuMjUtMS4xNy41OS0xLjY5Ljk4bC0yLjQ5LTFjLS4yMy0uMDktLjQ5IDAtLjYxLjIybC0yIDMuNDZjLS4xMy4yMi0uMDcuNDkuMTIuNjRsMi4xMSAxLjY1Yy0uMDQuMzItLjA3LjY1LS4wNy45OHMuMDMuNjYuMDcuOThsLTIuMTEgMS42NWMtLjE5LjE1LS4yNC40Mi0uMTIuNjRsMiAzLjQ2Yy4xMi4yMi4zOS4zLjYxLjIybDIuNDktMWMuNTIuNCAxLjA4LjczIDEuNjkuOThsLjM4IDIuNjVjLjAzLjI0LjI0LjQyLjQ5LjQyaDRjLjI1IDAgLjQ2LS4xOC40OS0uNDJsLjM4LTIuNjVjLjYxLS4yNSAxLjE3LS41OSAxLjY5LS45OGwyLjQ5IDFjLjIzLjA5LjQ5IDAgLjYxLS4yMmwyLTMuNDZjLjEyLS4yMi4wNy0uNDktLjEyLS42NGwtMi4xMS0xLjY1ek0xMiAxNS41Yy0xLjkzIDAtMy41LTEuNTctMy41LTMuNXMxLjU3LTMuNSAzLjUtMy41IDMuNSAxLjU3IDMuNSAzLjUtMS41NyAzLjUtMy41IDMuNXoiLz4KPC9zdmc+Cg==);
  --jp-icon-share: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTSAxOCAyIEMgMTYuMzU0OTkgMiAxNSAzLjM1NDk5MDQgMTUgNSBDIDE1IDUuMTkwOTUyOSAxNS4wMjE3OTEgNS4zNzcxMjI0IDE1LjA1NjY0MSA1LjU1ODU5MzggTCA3LjkyMTg3NSA5LjcyMDcwMzEgQyA3LjM5ODUzOTkgOS4yNzc4NTM5IDYuNzMyMDc3MSA5IDYgOSBDIDQuMzU0OTkwNCA5IDMgMTAuMzU0OTkgMyAxMiBDIDMgMTMuNjQ1MDEgNC4zNTQ5OTA0IDE1IDYgMTUgQyA2LjczMjA3NzEgMTUgNy4zOTg1Mzk5IDE0LjcyMjE0NiA3LjkyMTg3NSAxNC4yNzkyOTcgTCAxNS4wNTY2NDEgMTguNDM5NDUzIEMgMTUuMDIxNTU1IDE4LjYyMTUxNCAxNSAxOC44MDgzODYgMTUgMTkgQyAxNSAyMC42NDUwMSAxNi4zNTQ5OSAyMiAxOCAyMiBDIDE5LjY0NTAxIDIyIDIxIDIwLjY0NTAxIDIxIDE5IEMgMjEgMTcuMzU0OTkgMTkuNjQ1MDEgMTYgMTggMTYgQyAxNy4yNjc0OCAxNiAxNi42MDE1OTMgMTYuMjc5MzI4IDE2LjA3ODEyNSAxNi43MjI2NTYgTCA4Ljk0MzM1OTQgMTIuNTU4NTk0IEMgOC45NzgyMDk1IDEyLjM3NzEyMiA5IDEyLjE5MDk1MyA5IDEyIEMgOSAxMS44MDkwNDcgOC45NzgyMDk1IDExLjYyMjg3OCA4Ljk0MzM1OTQgMTEuNDQxNDA2IEwgMTYuMDc4MTI1IDcuMjc5Mjk2OSBDIDE2LjYwMTQ2IDcuNzIyMTQ2MSAxNy4yNjc5MjMgOCAxOCA4IEMgMTkuNjQ1MDEgOCAyMSA2LjY0NTAwOTYgMjEgNSBDIDIxIDMuMzU0OTkwNCAxOS42NDUwMSAyIDE4IDIgeiBNIDE4IDQgQyAxOC41NjQxMjkgNCAxOSA0LjQzNTg3MDYgMTkgNSBDIDE5IDUuNTY0MTI5NCAxOC41NjQxMjkgNiAxOCA2IEMgMTcuNDM1ODcxIDYgMTcgNS41NjQxMjk0IDE3IDUgQyAxNyA0LjQzNTg3MDYgMTcuNDM1ODcxIDQgMTggNCB6IE0gNiAxMSBDIDYuNTY0MTI5NCAxMSA3IDExLjQzNTg3MSA3IDEyIEMgNyAxMi41NjQxMjkgNi41NjQxMjk0IDEzIDYgMTMgQyA1LjQzNTg3MDYgMTMgNSAxMi41NjQxMjkgNSAxMiBDIDUgMTEuNDM1ODcxIDUuNDM1ODcwNiAxMSA2IDExIHogTSAxOCAxOCBDIDE4LjU2NDEyOSAxOCAxOSAxOC40MzU4NzEgMTkgMTkgQyAxOSAxOS41NjQxMjkgMTguNTY0MTI5IDIwIDE4IDIwIEMgMTcuNDM1ODcxIDIwIDE3IDE5LjU2NDEyOSAxNyAxOSBDIDE3IDE4LjQzNTg3MSAxNy40MzU4NzEgMTggMTggMTggeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-spreadsheet: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1jb250cmFzdDEganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNENBRjUwIiBkPSJNMi4yIDIuMnYxNy42aDE3LjZWMi4ySDIuMnptMTUuNCA3LjdoLTUuNVY0LjRoNS41djUuNXpNOS45IDQuNHY1LjVINC40VjQuNGg1LjV6bS01LjUgNy43aDUuNXY1LjVINC40di01LjV6bTcuNyA1LjV2LTUuNWg1LjV2NS41aC01LjV6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-stop: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIvPgogICAgICAgIDxwYXRoIGQ9Ik02IDZoMTJ2MTJINnoiLz4KICAgIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-tab: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTIxIDNIM2MtMS4xIDAtMiAuOS0yIDJ2MTRjMCAxLjEuOSAyIDIgMmgxOGMxLjEgMCAyLS45IDItMlY1YzAtMS4xLS45LTItMi0yem0wIDE2SDNWNWgxMHY0aDh2MTB6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-table-rows: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIvPgogICAgICAgIDxwYXRoIGQ9Ik0yMSw4SDNWNGgxOFY4eiBNMjEsMTBIM3Y0aDE4VjEweiBNMjEsMTZIM3Y0aDE4VjE2eiIvPgogICAgPC9nPgo8L3N2Zz4K);
  --jp-icon-tag: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjgiIGhlaWdodD0iMjgiIHZpZXdCb3g9IjAgMCA0MyAyOCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CgkJPHBhdGggZD0iTTI4LjgzMzIgMTIuMzM0TDMyLjk5OTggMTYuNTAwN0wzNy4xNjY1IDEyLjMzNEgyOC44MzMyWiIvPgoJCTxwYXRoIGQ9Ik0xNi4yMDk1IDIxLjYxMDRDMTUuNjg3MyAyMi4xMjk5IDE0Ljg0NDMgMjIuMTI5OSAxNC4zMjQ4IDIxLjYxMDRMNi45ODI5IDE0LjcyNDVDNi41NzI0IDE0LjMzOTQgNi4wODMxMyAxMy42MDk4IDYuMDQ3ODYgMTMuMDQ4MkM1Ljk1MzQ3IDExLjUyODggNi4wMjAwMiA4LjYxOTQ0IDYuMDY2MjEgNy4wNzY5NUM2LjA4MjgxIDYuNTE0NzcgNi41NTU0OCA2LjA0MzQ3IDcuMTE4MDQgNi4wMzA1NUM5LjA4ODYzIDUuOTg0NzMgMTMuMjYzOCA1LjkzNTc5IDEzLjY1MTggNi4zMjQyNUwyMS43MzY5IDEzLjYzOUMyMi4yNTYgMTQuMTU4NSAyMS43ODUxIDE1LjQ3MjQgMjEuMjYyIDE1Ljk5NDZMMTYuMjA5NSAyMS42MTA0Wk05Ljc3NTg1IDguMjY1QzkuMzM1NTEgNy44MjU2NiA4LjYyMzUxIDcuODI1NjYgOC4xODI4IDguMjY1QzcuNzQzNDYgOC43MDU3MSA3Ljc0MzQ2IDkuNDE3MzMgOC4xODI4IDkuODU2NjdDOC42MjM4MiAxMC4yOTY0IDkuMzM1ODIgMTAuMjk2NCA5Ljc3NTg1IDkuODU2NjdDMTAuMjE1NiA5LjQxNzMzIDEwLjIxNTYgOC43MDUzMyA5Ljc3NTg1IDguMjY1WiIvPgoJPC9nPgo8L3N2Zz4K);
  --jp-icon-terminal: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0IiA+CiAgICA8cmVjdCBjbGFzcz0ianAtdGVybWluYWwtaWNvbi1iYWNrZ3JvdW5kLWNvbG9yIGpwLWljb24tc2VsZWN0YWJsZSIgd2lkdGg9IjIwIiBoZWlnaHQ9IjIwIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyIDIpIiBmaWxsPSIjMzMzMzMzIi8+CiAgICA8cGF0aCBjbGFzcz0ianAtdGVybWluYWwtaWNvbi1jb2xvciBqcC1pY29uLXNlbGVjdGFibGUtaW52ZXJzZSIgZD0iTTUuMDU2NjQgOC43NjE3MkM1LjA1NjY0IDguNTk3NjYgNS4wMzEyNSA4LjQ1MzEyIDQuOTgwNDcgOC4zMjgxMkM0LjkzMzU5IDguMTk5MjIgNC44NTU0NyA4LjA4MjAzIDQuNzQ2MDkgNy45NzY1NkM0LjY0MDYyIDcuODcxMDkgNC41IDcuNzc1MzkgNC4zMjQyMiA3LjY4OTQ1QzQuMTUyMzQgNy41OTk2MSAzLjk0MzM2IDcuNTExNzIgMy42OTcyNyA3LjQyNTc4QzMuMzAyNzMgNy4yODUxNiAyLjk0MzM2IDcuMTM2NzIgMi42MTkxNCA2Ljk4MDQ3QzIuMjk0OTIgNi44MjQyMiAyLjAxNzU4IDYuNjQyNTggMS43ODcxMSA2LjQzNTU1QzEuNTYwNTUgNi4yMjg1MiAxLjM4NDc3IDUuOTg4MjggMS4yNTk3NyA1LjcxNDg0QzEuMTM0NzcgNS40Mzc1IDEuMDcyMjcgNS4xMDkzOCAxLjA3MjI3IDQuNzMwNDdDMS4wNzIyNyA0LjM5ODQ0IDEuMTI4OTEgNC4wOTU3IDEuMjQyMTkgMy44MjIyN0MxLjM1NTQ3IDMuNTQ0OTIgMS41MTU2MiAzLjMwNDY5IDEuNzIyNjYgMy4xMDE1NkMxLjkyOTY5IDIuODk4NDQgMi4xNzk2OSAyLjczNDM3IDIuNDcyNjYgMi42MDkzOEMyLjc2NTYyIDIuNDg0MzggMy4wOTE4IDIuNDA0MyAzLjQ1MTE3IDIuMzY5MTRWMS4xMDkzOEg0LjM4ODY3VjIuMzgwODZDNC43NDAyMyAyLjQyNzczIDUuMDU2NjQgMi41MjM0NCA1LjMzNzg5IDIuNjY3OTdDNS42MTkxNCAyLjgxMjUgNS44NTc0MiAzLjAwMTk1IDYuMDUyNzMgMy4yMzYzM0M2LjI1MTk1IDMuNDY2OCA2LjQwNDMgMy43NDAyMyA2LjUwOTc3IDQuMDU2NjRDNi42MTkxNCA0LjM2OTE0IDYuNjczODMgNC43MjA3IDYuNjczODMgNS4xMTEzM0g1LjA0NDkyQzUuMDQ0OTIgNC42Mzg2NyA0LjkzNzUgNC4yODEyNSA0LjcyMjY2IDQuMDM5MDZDNC41MDc4MSAzLjc5Mjk3IDQuMjE2OCAzLjY2OTkyIDMuODQ5NjEgMy42Njk5MkMzLjY1MDM5IDMuNjY5OTIgMy40NzY1NiAzLjY5NzI3IDMuMzI4MTIgMy43NTE5NUMzLjE4MzU5IDMuODAyNzMgMy4wNjQ0NSAzLjg3Njk1IDIuOTcwNyAzLjk3NDYxQzIuODc2OTUgNC4wNjgzNiAyLjgwNjY0IDQuMTc5NjkgMi43NTk3NyA0LjMwODU5QzIuNzE2OCA0LjQzNzUgMi42OTUzMSA0LjU3ODEyIDIuNjk1MzEgNC43MzA0N0MyLjY5NTMxIDQuODgyODEgMi43MTY4IDUuMDE5NTMgMi43NTk3NyA1LjE0MDYyQzIuODA2NjQgNS4yNTc4MSAyLjg4MjgxIDUuMzY3MTkgMi45ODgyOCA1LjQ2ODc1QzMuMDk3NjYgNS41NzAzMSAzLjI0MDIzIDUuNjY3OTcgMy40MTYwMiA1Ljc2MTcyQzMuNTkxOCA1Ljg1MTU2IDMuODEwNTUgNS45NDMzNiA0LjA3MjI3IDYuMDM3MTFDNC40NjY4IDYuMTg1NTUgNC44MjQyMiA2LjMzOTg0IDUuMTQ0NTMgNi41QzUuNDY0ODQgNi42NTYyNSA1LjczODI4IDYuODM5ODQgNS45NjQ4NCA3LjA1MDc4QzYuMTk1MzEgNy4yNTc4MSA2LjM3MTA5IDcuNSA2LjQ5MjE5IDcuNzc3MzRDNi42MTcxOSA4LjA1MDc4IDYuNjc5NjkgOC4zNzUgNi42Nzk2OSA4Ljc1QzYuNjc5NjkgOS4wOTM3NSA2LjYyMzA1IDkuNDA0MyA2LjUwOTc3IDkuNjgxNjRDNi4zOTY0OCA5Ljk1NTA4IDYuMjM0MzggMTAuMTkxNCA2LjAyMzQ0IDEwLjM5MDZDNS44MTI1IDEwLjU4OTggNS41NTg1OSAxMC43NSA1LjI2MTcyIDEwLjg3MTFDNC45NjQ4NCAxMC45ODgzIDQuNjMyODEgMTEuMDY0NSA0LjI2NTYyIDExLjA5OTZWMTIuMjQ4SDMuMzMzOThWMTEuMDk5NkMzLjAwMTk1IDExLjA2ODQgMi42Nzk2OSAxMC45OTYxIDIuMzY3MTkgMTAuODgyOEMyLjA1NDY5IDEwLjc2NTYgMS43NzczNCAxMC41OTc3IDEuNTM1MTYgMTAuMzc4OUMxLjI5Njg4IDEwLjE2MDIgMS4xMDU0NyA5Ljg4NDc3IDAuOTYwOTM4IDkuNTUyNzNDMC44MTY0MDYgOS4yMTY4IDAuNzQ0MTQxIDguODE0NDUgMC43NDQxNDEgOC4zNDU3SDIuMzc4OTFDMi4zNzg5MSA4LjYyNjk1IDIuNDE5OTIgOC44NjMyOCAyLjUwMTk1IDkuMDU0NjlDMi41ODM5OCA5LjI0MjE5IDIuNjg5NDUgOS4zOTI1OCAyLjgxODM2IDkuNTA1ODZDMi45NTExNyA5LjYxNTIzIDMuMTAxNTYgOS42OTMzNiAzLjI2OTUzIDkuNzQwMjNDMy40Mzc1IDkuNzg3MTEgMy42MDkzOCA5LjgxMDU1IDMuNzg1MTYgOS44MTA1NUM0LjIwMzEyIDkuODEwNTUgNC41MTk1MyA5LjcxMjg5IDQuNzM0MzggOS41MTc1OEM0Ljk0OTIyIDkuMzIyMjcgNS4wNTY2NCA5LjA3MDMxIDUuMDU2NjQgOC43NjE3MlpNMTMuNDE4IDEyLjI3MTVIOC4wNzQyMlYxMUgxMy40MThWMTIuMjcxNVoiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDMuOTUyNjQgNikiIGZpbGw9IndoaXRlIi8+Cjwvc3ZnPgo=);
  --jp-icon-text-editor: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtdGV4dC1lZGl0b3ItaWNvbi1jb2xvciBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiM2MTYxNjEiIGQ9Ik0xNSAxNUgzdjJoMTJ2LTJ6bTAtOEgzdjJoMTJWN3pNMyAxM2gxOHYtMkgzdjJ6bTAgOGgxOHYtMkgzdjJ6TTMgM3YyaDE4VjNIM3oiLz4KPC9zdmc+Cg==);
  --jp-icon-toc: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxwYXRoIGQ9Ik03LDVIMjFWN0g3VjVNNywxM1YxMUgyMVYxM0g3TTQsNC41QTEuNSwxLjUgMCAwLDEgNS41LDZBMS41LDEuNSAwIDAsMSA0LDcuNUExLjUsMS41IDAgMCwxIDIuNSw2QTEuNSwxLjUgMCAwLDEgNCw0LjVNNCwxMC41QTEuNSwxLjUgMCAwLDEgNS41LDEyQTEuNSwxLjUgMCAwLDEgNCwxMy41QTEuNSwxLjUgMCAwLDEgMi41LDEyQTEuNSwxLjUgMCAwLDEgNCwxMC41TTcsMTlWMTdIMjFWMTlIN000LDE2LjVBMS41LDEuNSAwIDAsMSA1LjUsMThBMS41LDEuNSAwIDAsMSA0LDE5LjVBMS41LDEuNSAwIDAsMSAyLjUsMThBMS41LDEuNSAwIDAsMSA0LDE2LjVaIiAvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-tree-view: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIvPgogICAgICAgIDxwYXRoIGQ9Ik0yMiAxMVYzaC03djNIOVYzSDJ2OGg3VjhoMnYxMGg0djNoN3YtOGgtN3YzaC0yVjhoMnYzeiIvPgogICAgPC9nPgo8L3N2Zz4K);
  --jp-icon-trusted: url(data:image/svg+xml;base64,PHN2ZyBmaWxsPSJub25lIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI1Ij4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiIgc3Ryb2tlPSIjMzMzMzMzIiBzdHJva2Utd2lkdGg9IjIiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDIgMykiIGQ9Ik0xLjg2MDk0IDExLjQ0MDlDMC44MjY0NDggOC43NzAyNyAwLjg2Mzc3OSA2LjA1NzY0IDEuMjQ5MDcgNC4xOTkzMkMyLjQ4MjA2IDMuOTMzNDcgNC4wODA2OCAzLjQwMzQ3IDUuNjAxMDIgMi44NDQ5QzcuMjM1NDkgMi4yNDQ0IDguODU2NjYgMS41ODE1IDkuOTg3NiAxLjA5NTM5QzExLjA1OTcgMS41ODM0MSAxMi42MDk0IDIuMjQ0NCAxNC4yMTggMi44NDMzOUMxNS43NTAzIDMuNDEzOTQgMTcuMzk5NSAzLjk1MjU4IDE4Ljc1MzkgNC4yMTM4NUMxOS4xMzY0IDYuMDcxNzcgMTkuMTcwOSA4Ljc3NzIyIDE4LjEzOSAxMS40NDA5QzE3LjAzMDMgMTQuMzAzMiAxNC42NjY4IDE3LjE4NDQgOS45OTk5OSAxOC45MzU0QzUuMzMzMiAxNy4xODQ0IDIuOTY5NjggMTQuMzAzMiAxLjg2MDk0IDExLjQ0MDlaIi8+CiAgICA8cGF0aCBjbGFzcz0ianAtaWNvbjIiIGZpbGw9IiMzMzMzMzMiIHN0cm9rZT0iIzMzMzMzMyIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoOCA5Ljg2NzE5KSIgZD0iTTIuODYwMTUgNC44NjUzNUwwLjcyNjU0OSAyLjk5OTU5TDAgMy42MzA0NUwyLjg2MDE1IDYuMTMxNTdMOCAwLjYzMDg3Mkw3LjI3ODU3IDBMMi44NjAxNSA0Ljg2NTM1WiIvPgo8L3N2Zz4K);
  --jp-icon-undo: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEyLjUgOGMtMi42NSAwLTUuMDUuOTktNi45IDIuNkwyIDd2OWg5bC0zLjYyLTMuNjJjMS4zOS0xLjE2IDMuMTYtMS44OCA1LjEyLTEuODggMy41NCAwIDYuNTUgMi4zMSA3LjYgNS41bDIuMzctLjc4QzIxLjA4IDExLjAzIDE3LjE1IDggMTIuNSA4eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-user: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTE2IDdhNCA0IDAgMTEtOCAwIDQgNCAwIDAxOCAwek0xMiAxNGE3IDcgMCAwMC03IDdoMTRhNyA3IDAgMDAtNy03eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-users: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZlcnNpb249IjEuMSIgdmlld0JveD0iMCAwIDM2IDI0IiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPgogPGcgY2xhc3M9ImpwLWljb24zIiB0cmFuc2Zvcm09Im1hdHJpeCgxLjczMjcgMCAwIDEuNzMyNyAtMy42MjgyIC4wOTk1NzcpIiBmaWxsPSIjNjE2MTYxIj4KICA8cGF0aCB0cmFuc2Zvcm09Im1hdHJpeCgxLjUsMCwwLDEuNSwwLC02KSIgZD0ibTEyLjE4NiA3LjUwOThjLTEuMDUzNSAwLTEuOTc1NyAwLjU2NjUtMi40Nzg1IDEuNDEwMiAwLjc1MDYxIDAuMzEyNzcgMS4zOTc0IDAuODI2NDggMS44NzMgMS40NzI3aDMuNDg2M2MwLTEuNTkyLTEuMjg4OS0yLjg4MjgtMi44ODA5LTIuODgyOHoiLz4KICA8cGF0aCBkPSJtMjAuNDY1IDIuMzg5NWEyLjE4ODUgMi4xODg1IDAgMCAxLTIuMTg4NCAyLjE4ODUgMi4xODg1IDIuMTg4NSAwIDAgMS0yLjE4ODUtMi4xODg1IDIuMTg4NSAyLjE4ODUgMCAwIDEgMi4xODg1LTIuMTg4NSAyLjE4ODUgMi4xODg1IDAgMCAxIDIuMTg4NCAyLjE4ODV6Ii8+CiAgPHBhdGggdHJhbnNmb3JtPSJtYXRyaXgoMS41LDAsMCwxLjUsMCwtNikiIGQ9Im0zLjU4OTggOC40MjE5Yy0xLjExMjYgMC0yLjAxMzcgMC45MDExMS0yLjAxMzcgMi4wMTM3aDIuODE0NWMwLjI2Nzk3LTAuMzczMDkgMC41OTA3LTAuNzA0MzUgMC45NTg5OC0wLjk3ODUyLTAuMzQ0MzMtMC42MTY4OC0xLjAwMzEtMS4wMzUyLTEuNzU5OC0xLjAzNTJ6Ii8+CiAgPHBhdGggZD0ibTYuOTE1NCA0LjYyM2ExLjUyOTQgMS41Mjk0IDAgMCAxLTEuNTI5NCAxLjUyOTQgMS41Mjk0IDEuNTI5NCAwIDAgMS0xLjUyOTQtMS41Mjk0IDEuNTI5NCAxLjUyOTQgMCAwIDEgMS41Mjk0LTEuNTI5NCAxLjUyOTQgMS41Mjk0IDAgMCAxIDEuNTI5NCAxLjUyOTR6Ii8+CiAgPHBhdGggZD0ibTYuMTM1IDEzLjUzNWMwLTMuMjM5MiAyLjYyNTktNS44NjUgNS44NjUtNS44NjUgMy4yMzkyIDAgNS44NjUgMi42MjU5IDUuODY1IDUuODY1eiIvPgogIDxjaXJjbGUgY3g9IjEyIiBjeT0iMy43Njg1IiByPSIyLjk2ODUiLz4KIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-vega: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8ZyBjbGFzcz0ianAtaWNvbjEganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjMjEyMTIxIj4KICAgIDxwYXRoIGQ9Ik0xMC42IDUuNGwyLjItMy4ySDIuMnY3LjNsNC02LjZ6Ii8+CiAgICA8cGF0aCBkPSJNMTUuOCAyLjJsLTQuNCA2LjZMNyA2LjNsLTQuOCA4djUuNWgxNy42VjIuMmgtNHptLTcgMTUuNEg1LjV2LTQuNGgzLjN2NC40em00LjQgMEg5LjhWOS44aDMuNHY3Ljh6bTQuNCAwaC0zLjRWNi41aDMuNHYxMS4xeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-word: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwIDIwIj4KIDxnIGNsYXNzPSJqcC1pY29uMiIgZmlsbD0iIzQxNDE0MSI+CiAgPHJlY3QgeD0iMiIgeT0iMiIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2Ii8+CiA8L2c+CiA8ZyBjbGFzcz0ianAtaWNvbi1hY2NlbnQyIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSguNDMgLjA0MDEpIiBmaWxsPSIjZmZmIj4KICA8cGF0aCBkPSJtNC4xNCA4Ljc2cTAuMDY4Mi0xLjg5IDIuNDItMS44OSAxLjE2IDAgMS42OCAwLjQyIDAuNTY3IDAuNDEgMC41NjcgMS4xNnYzLjQ3cTAgMC40NjIgMC41MTQgMC40NjIgMC4xMDMgMCAwLjItMC4wMjMxdjAuNzE0cS0wLjM5OSAwLjEwMy0wLjY1MSAwLjEwMy0wLjQ1MiAwLTAuNjkzLTAuMjItMC4yMzEtMC4yLTAuMjg0LTAuNjYyLTAuOTU2IDAuODcyLTIgMC44NzItMC45MDMgMC0xLjQ3LTAuNDcyLTAuNTI1LTAuNDcyLTAuNTI1LTEuMjYgMC0wLjI2MiAwLjA0NTItMC40NzIgMC4wNTY3LTAuMjIgMC4xMTYtMC4zNzggMC4wNjgyLTAuMTY4IDAuMjMxLTAuMzA0IDAuMTU4LTAuMTQ3IDAuMjYyLTAuMjQyIDAuMTE2LTAuMDkxNCAwLjM2OC0wLjE2OCAwLjI2Mi0wLjA5MTQgMC4zOTktMC4xMjYgMC4xMzYtMC4wNDUyIDAuNDcyLTAuMTAzIDAuMzM2LTAuMDU3OCAwLjUwNC0wLjA3OTggMC4xNTgtMC4wMjMxIDAuNTY3LTAuMDc5OCAwLjU1Ni0wLjA2ODIgMC43NzctMC4yMjEgMC4yMi0wLjE1MiAwLjIyLTAuNDQxdi0wLjI1MnEwLTAuNDMtMC4zNTctMC42NjItMC4zMzYtMC4yMzEtMC45NzYtMC4yMzEtMC42NjIgMC0wLjk5OCAwLjI2Mi0wLjMzNiAwLjI1Mi0wLjM5OSAwLjc5OHptMS44OSAzLjY4cTAuNzg4IDAgMS4yNi0wLjQxIDAuNTA0LTAuNDIgMC41MDQtMC45MDN2LTEuMDVxLTAuMjg0IDAuMTM2LTAuODYxIDAuMjMxLTAuNTY3IDAuMDkxNC0wLjk4NyAwLjE1OC0wLjQyIDAuMDY4Mi0wLjc2NiAwLjMyNi0wLjMzNiAwLjI1Mi0wLjMzNiAwLjcwNHQwLjMwNCAwLjcwNCAwLjg2MSAwLjI1MnoiIHN0cm9rZS13aWR0aD0iMS4wNSIvPgogIDxwYXRoIGQ9Im0xMCA0LjU2aDAuOTQ1djMuMTVxMC42NTEtMC45NzYgMS44OS0wLjk3NiAxLjE2IDAgMS44OSAwLjg0IDAuNjgyIDAuODQgMC42ODIgMi4zMSAwIDEuNDctMC43MDQgMi40Mi0wLjcwNCAwLjg4Mi0xLjg5IDAuODgyLTEuMjYgMC0xLjg5LTEuMDJ2MC43NjZoLTAuODV6bTIuNjIgMy4wNHEtMC43NDYgMC0xLjE2IDAuNjQtMC40NTIgMC42My0wLjQ1MiAxLjY4IDAgMS4wNSAwLjQ1MiAxLjY4dDEuMTYgMC42M3EwLjc3NyAwIDEuMjYtMC42MyAwLjQ5NC0wLjY0IDAuNDk0LTEuNjggMC0xLjA1LTAuNDcyLTEuNjgtMC40NjItMC42NC0xLjI2LTAuNjR6IiBzdHJva2Utd2lkdGg9IjEuMDUiLz4KICA8cGF0aCBkPSJtMi43MyAxNS44IDEzLjYgMC4wMDgxYzAuMDA2OSAwIDAtMi42IDAtMi42IDAtMC4wMDc4LTEuMTUgMC0xLjE1IDAtMC4wMDY5IDAtMC4wMDgzIDEuNS0wLjAwODMgMS41LTJlLTMgLTAuMDAxNC0xMS4zLTAuMDAxNC0xMS4zLTAuMDAxNGwtMC4wMDU5Mi0xLjVjMC0wLjAwNzgtMS4xNyAwLjAwMTMtMS4xNyAwLjAwMTN6IiBzdHJva2Utd2lkdGg9Ii45NzUiLz4KIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-yaml: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8ZyBjbGFzcz0ianAtaWNvbi1jb250cmFzdDIganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjRDgxQjYwIj4KICAgIDxwYXRoIGQ9Ik03LjIgMTguNnYtNS40TDMgNS42aDMuM2wxLjQgMy4xYy4zLjkuNiAxLjYgMSAyLjUuMy0uOC42LTEuNiAxLTIuNWwxLjQtMy4xaDMuNGwtNC40IDcuNnY1LjVsLTIuOS0uMXoiLz4KICAgIDxjaXJjbGUgY2xhc3M9InN0MCIgY3g9IjE3LjYiIGN5PSIxNi41IiByPSIyLjEiLz4KICAgIDxjaXJjbGUgY2xhc3M9InN0MCIgY3g9IjE3LjYiIGN5PSIxMSIgcj0iMi4xIi8+CiAgPC9nPgo8L3N2Zz4K);
}

/* Icon CSS class declarations */

.jp-AddAboveIcon {
  background-image: var(--jp-icon-add-above);
}

.jp-AddBelowIcon {
  background-image: var(--jp-icon-add-below);
}

.jp-AddIcon {
  background-image: var(--jp-icon-add);
}

.jp-BellIcon {
  background-image: var(--jp-icon-bell);
}

.jp-BugDotIcon {
  background-image: var(--jp-icon-bug-dot);
}

.jp-BugIcon {
  background-image: var(--jp-icon-bug);
}

.jp-BuildIcon {
  background-image: var(--jp-icon-build);
}

.jp-CaretDownEmptyIcon {
  background-image: var(--jp-icon-caret-down-empty);
}

.jp-CaretDownEmptyThinIcon {
  background-image: var(--jp-icon-caret-down-empty-thin);
}

.jp-CaretDownIcon {
  background-image: var(--jp-icon-caret-down);
}

.jp-CaretLeftIcon {
  background-image: var(--jp-icon-caret-left);
}

.jp-CaretRightIcon {
  background-image: var(--jp-icon-caret-right);
}

.jp-CaretUpEmptyThinIcon {
  background-image: var(--jp-icon-caret-up-empty-thin);
}

.jp-CaretUpIcon {
  background-image: var(--jp-icon-caret-up);
}

.jp-CaseSensitiveIcon {
  background-image: var(--jp-icon-case-sensitive);
}

.jp-CheckIcon {
  background-image: var(--jp-icon-check);
}

.jp-CircleEmptyIcon {
  background-image: var(--jp-icon-circle-empty);
}

.jp-CircleIcon {
  background-image: var(--jp-icon-circle);
}

.jp-ClearIcon {
  background-image: var(--jp-icon-clear);
}

.jp-CloseIcon {
  background-image: var(--jp-icon-close);
}

.jp-CodeCheckIcon {
  background-image: var(--jp-icon-code-check);
}

.jp-CodeIcon {
  background-image: var(--jp-icon-code);
}

.jp-CollapseAllIcon {
  background-image: var(--jp-icon-collapse-all);
}

.jp-ConsoleIcon {
  background-image: var(--jp-icon-console);
}

.jp-CopyIcon {
  background-image: var(--jp-icon-copy);
}

.jp-CopyrightIcon {
  background-image: var(--jp-icon-copyright);
}

.jp-CutIcon {
  background-image: var(--jp-icon-cut);
}

.jp-DeleteIcon {
  background-image: var(--jp-icon-delete);
}

.jp-DownloadIcon {
  background-image: var(--jp-icon-download);
}

.jp-DuplicateIcon {
  background-image: var(--jp-icon-duplicate);
}

.jp-EditIcon {
  background-image: var(--jp-icon-edit);
}

.jp-EllipsesIcon {
  background-image: var(--jp-icon-ellipses);
}

.jp-ErrorIcon {
  background-image: var(--jp-icon-error);
}

.jp-ExpandAllIcon {
  background-image: var(--jp-icon-expand-all);
}

.jp-ExtensionIcon {
  background-image: var(--jp-icon-extension);
}

.jp-FastForwardIcon {
  background-image: var(--jp-icon-fast-forward);
}

.jp-FileIcon {
  background-image: var(--jp-icon-file);
}

.jp-FileUploadIcon {
  background-image: var(--jp-icon-file-upload);
}

.jp-FilterDotIcon {
  background-image: var(--jp-icon-filter-dot);
}

.jp-FilterIcon {
  background-image: var(--jp-icon-filter);
}

.jp-FilterListIcon {
  background-image: var(--jp-icon-filter-list);
}

.jp-FolderFavoriteIcon {
  background-image: var(--jp-icon-folder-favorite);
}

.jp-FolderIcon {
  background-image: var(--jp-icon-folder);
}

.jp-HomeIcon {
  background-image: var(--jp-icon-home);
}

.jp-Html5Icon {
  background-image: var(--jp-icon-html5);
}

.jp-ImageIcon {
  background-image: var(--jp-icon-image);
}

.jp-InfoIcon {
  background-image: var(--jp-icon-info);
}

.jp-InspectorIcon {
  background-image: var(--jp-icon-inspector);
}

.jp-JsonIcon {
  background-image: var(--jp-icon-json);
}

.jp-JuliaIcon {
  background-image: var(--jp-icon-julia);
}

.jp-JupyterFaviconIcon {
  background-image: var(--jp-icon-jupyter-favicon);
}

.jp-JupyterIcon {
  background-image: var(--jp-icon-jupyter);
}

.jp-JupyterlabWordmarkIcon {
  background-image: var(--jp-icon-jupyterlab-wordmark);
}

.jp-KernelIcon {
  background-image: var(--jp-icon-kernel);
}

.jp-KeyboardIcon {
  background-image: var(--jp-icon-keyboard);
}

.jp-LaunchIcon {
  background-image: var(--jp-icon-launch);
}

.jp-LauncherIcon {
  background-image: var(--jp-icon-launcher);
}

.jp-LineFormIcon {
  background-image: var(--jp-icon-line-form);
}

.jp-LinkIcon {
  background-image: var(--jp-icon-link);
}

.jp-ListIcon {
  background-image: var(--jp-icon-list);
}

.jp-MarkdownIcon {
  background-image: var(--jp-icon-markdown);
}

.jp-MoveDownIcon {
  background-image: var(--jp-icon-move-down);
}

.jp-MoveUpIcon {
  background-image: var(--jp-icon-move-up);
}

.jp-NewFolderIcon {
  background-image: var(--jp-icon-new-folder);
}

.jp-NotTrustedIcon {
  background-image: var(--jp-icon-not-trusted);
}

.jp-NotebookIcon {
  background-image: var(--jp-icon-notebook);
}

.jp-NumberingIcon {
  background-image: var(--jp-icon-numbering);
}

.jp-OfflineBoltIcon {
  background-image: var(--jp-icon-offline-bolt);
}

.jp-PaletteIcon {
  background-image: var(--jp-icon-palette);
}

.jp-PasteIcon {
  background-image: var(--jp-icon-paste);
}

.jp-PdfIcon {
  background-image: var(--jp-icon-pdf);
}

.jp-PythonIcon {
  background-image: var(--jp-icon-python);
}

.jp-RKernelIcon {
  background-image: var(--jp-icon-r-kernel);
}

.jp-ReactIcon {
  background-image: var(--jp-icon-react);
}

.jp-RedoIcon {
  background-image: var(--jp-icon-redo);
}

.jp-RefreshIcon {
  background-image: var(--jp-icon-refresh);
}

.jp-RegexIcon {
  background-image: var(--jp-icon-regex);
}

.jp-RunIcon {
  background-image: var(--jp-icon-run);
}

.jp-RunningIcon {
  background-image: var(--jp-icon-running);
}

.jp-SaveIcon {
  background-image: var(--jp-icon-save);
}

.jp-SearchIcon {
  background-image: var(--jp-icon-search);
}

.jp-SettingsIcon {
  background-image: var(--jp-icon-settings);
}

.jp-ShareIcon {
  background-image: var(--jp-icon-share);
}

.jp-SpreadsheetIcon {
  background-image: var(--jp-icon-spreadsheet);
}

.jp-StopIcon {
  background-image: var(--jp-icon-stop);
}

.jp-TabIcon {
  background-image: var(--jp-icon-tab);
}

.jp-TableRowsIcon {
  background-image: var(--jp-icon-table-rows);
}

.jp-TagIcon {
  background-image: var(--jp-icon-tag);
}

.jp-TerminalIcon {
  background-image: var(--jp-icon-terminal);
}

.jp-TextEditorIcon {
  background-image: var(--jp-icon-text-editor);
}

.jp-TocIcon {
  background-image: var(--jp-icon-toc);
}

.jp-TreeViewIcon {
  background-image: var(--jp-icon-tree-view);
}

.jp-TrustedIcon {
  background-image: var(--jp-icon-trusted);
}

.jp-UndoIcon {
  background-image: var(--jp-icon-undo);
}

.jp-UserIcon {
  background-image: var(--jp-icon-user);
}

.jp-UsersIcon {
  background-image: var(--jp-icon-users);
}

.jp-VegaIcon {
  background-image: var(--jp-icon-vega);
}

.jp-WordIcon {
  background-image: var(--jp-icon-word);
}

.jp-YamlIcon {
  background-image: var(--jp-icon-yaml);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/**
 * (DEPRECATED) Support for consuming icons as CSS background images
 */

.jp-Icon,
.jp-MaterialIcon {
  background-position: center;
  background-repeat: no-repeat;
  background-size: 16px;
  min-width: 16px;
  min-height: 16px;
}

.jp-Icon-cover {
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
}

/**
 * (DEPRECATED) Support for specific CSS icon sizes
 */

.jp-Icon-16 {
  background-size: 16px;
  min-width: 16px;
  min-height: 16px;
}

.jp-Icon-18 {
  background-size: 18px;
  min-width: 18px;
  min-height: 18px;
}

.jp-Icon-20 {
  background-size: 20px;
  min-width: 20px;
  min-height: 20px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.lm-TabBar .lm-TabBar-addButton {
  align-items: center;
  display: flex;
  padding: 4px;
  padding-bottom: 5px;
  margin-right: 1px;
  background-color: var(--jp-layout-color2);
}

.lm-TabBar .lm-TabBar-addButton:hover {
  background-color: var(--jp-layout-color1);
}

.lm-DockPanel-tabBar .lm-TabBar-tab {
  width: var(--jp-private-horizontal-tab-width);
}

.lm-DockPanel-tabBar .lm-TabBar-content {
  flex: unset;
}

.lm-DockPanel-tabBar[data-orientation='horizontal'] {
  flex: 1 1 auto;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/**
 * Support for icons as inline SVG HTMLElements
 */

/* recolor the primary elements of an icon */
.jp-icon0[fill] {
  fill: var(--jp-inverse-layout-color0);
}

.jp-icon1[fill] {
  fill: var(--jp-inverse-layout-color1);
}

.jp-icon2[fill] {
  fill: var(--jp-inverse-layout-color2);
}

.jp-icon3[fill] {
  fill: var(--jp-inverse-layout-color3);
}

.jp-icon4[fill] {
  fill: var(--jp-inverse-layout-color4);
}

.jp-icon0[stroke] {
  stroke: var(--jp-inverse-layout-color0);
}

.jp-icon1[stroke] {
  stroke: var(--jp-inverse-layout-color1);
}

.jp-icon2[stroke] {
  stroke: var(--jp-inverse-layout-color2);
}

.jp-icon3[stroke] {
  stroke: var(--jp-inverse-layout-color3);
}

.jp-icon4[stroke] {
  stroke: var(--jp-inverse-layout-color4);
}

/* recolor the accent elements of an icon */
.jp-icon-accent0[fill] {
  fill: var(--jp-layout-color0);
}

.jp-icon-accent1[fill] {
  fill: var(--jp-layout-color1);
}

.jp-icon-accent2[fill] {
  fill: var(--jp-layout-color2);
}

.jp-icon-accent3[fill] {
  fill: var(--jp-layout-color3);
}

.jp-icon-accent4[fill] {
  fill: var(--jp-layout-color4);
}

.jp-icon-accent0[stroke] {
  stroke: var(--jp-layout-color0);
}

.jp-icon-accent1[stroke] {
  stroke: var(--jp-layout-color1);
}

.jp-icon-accent2[stroke] {
  stroke: var(--jp-layout-color2);
}

.jp-icon-accent3[stroke] {
  stroke: var(--jp-layout-color3);
}

.jp-icon-accent4[stroke] {
  stroke: var(--jp-layout-color4);
}

/* set the color of an icon to transparent */
.jp-icon-none[fill] {
  fill: none;
}

.jp-icon-none[stroke] {
  stroke: none;
}

/* brand icon colors. Same for light and dark */
.jp-icon-brand0[fill] {
  fill: var(--jp-brand-color0);
}

.jp-icon-brand1[fill] {
  fill: var(--jp-brand-color1);
}

.jp-icon-brand2[fill] {
  fill: var(--jp-brand-color2);
}

.jp-icon-brand3[fill] {
  fill: var(--jp-brand-color3);
}

.jp-icon-brand4[fill] {
  fill: var(--jp-brand-color4);
}

.jp-icon-brand0[stroke] {
  stroke: var(--jp-brand-color0);
}

.jp-icon-brand1[stroke] {
  stroke: var(--jp-brand-color1);
}

.jp-icon-brand2[stroke] {
  stroke: var(--jp-brand-color2);
}

.jp-icon-brand3[stroke] {
  stroke: var(--jp-brand-color3);
}

.jp-icon-brand4[stroke] {
  stroke: var(--jp-brand-color4);
}

/* warn icon colors. Same for light and dark */
.jp-icon-warn0[fill] {
  fill: var(--jp-warn-color0);
}

.jp-icon-warn1[fill] {
  fill: var(--jp-warn-color1);
}

.jp-icon-warn2[fill] {
  fill: var(--jp-warn-color2);
}

.jp-icon-warn3[fill] {
  fill: var(--jp-warn-color3);
}

.jp-icon-warn0[stroke] {
  stroke: var(--jp-warn-color0);
}

.jp-icon-warn1[stroke] {
  stroke: var(--jp-warn-color1);
}

.jp-icon-warn2[stroke] {
  stroke: var(--jp-warn-color2);
}

.jp-icon-warn3[stroke] {
  stroke: var(--jp-warn-color3);
}

/* icon colors that contrast well with each other and most backgrounds */
.jp-icon-contrast0[fill] {
  fill: var(--jp-icon-contrast-color0);
}

.jp-icon-contrast1[fill] {
  fill: var(--jp-icon-contrast-color1);
}

.jp-icon-contrast2[fill] {
  fill: var(--jp-icon-contrast-color2);
}

.jp-icon-contrast3[fill] {
  fill: var(--jp-icon-contrast-color3);
}

.jp-icon-contrast0[stroke] {
  stroke: var(--jp-icon-contrast-color0);
}

.jp-icon-contrast1[stroke] {
  stroke: var(--jp-icon-contrast-color1);
}

.jp-icon-contrast2[stroke] {
  stroke: var(--jp-icon-contrast-color2);
}

.jp-icon-contrast3[stroke] {
  stroke: var(--jp-icon-contrast-color3);
}

.jp-icon-dot[fill] {
  fill: var(--jp-warn-color0);
}

.jp-jupyter-icon-color[fill] {
  fill: var(--jp-jupyter-icon-color, var(--jp-warn-color0));
}

.jp-notebook-icon-color[fill] {
  fill: var(--jp-notebook-icon-color, var(--jp-warn-color0));
}

.jp-json-icon-color[fill] {
  fill: var(--jp-json-icon-color, var(--jp-warn-color1));
}

.jp-console-icon-color[fill] {
  fill: var(--jp-console-icon-color, white);
}

.jp-console-icon-background-color[fill] {
  fill: var(--jp-console-icon-background-color, var(--jp-brand-color1));
}

.jp-terminal-icon-color[fill] {
  fill: var(--jp-terminal-icon-color, var(--jp-layout-color2));
}

.jp-terminal-icon-background-color[fill] {
  fill: var(
    --jp-terminal-icon-background-color,
    var(--jp-inverse-layout-color2)
  );
}

.jp-text-editor-icon-color[fill] {
  fill: var(--jp-text-editor-icon-color, var(--jp-inverse-layout-color3));
}

.jp-inspector-icon-color[fill] {
  fill: var(--jp-inspector-icon-color, var(--jp-inverse-layout-color3));
}

/* CSS for icons in selected filebrowser listing items */
.jp-DirListing-item.jp-mod-selected .jp-icon-selectable[fill] {
  fill: #fff;
}

.jp-DirListing-item.jp-mod-selected .jp-icon-selectable-inverse[fill] {
  fill: var(--jp-brand-color1);
}

/* stylelint-disable selector-max-class, selector-max-compound-selectors */

/**
* TODO: come up with non css-hack solution for showing the busy icon on top
*  of the close icon
* CSS for complex behavior of close icon of tabs in the main area tabbar
*/
.lm-DockPanel-tabBar
  .lm-TabBar-tab.lm-mod-closable.jp-mod-dirty
  > .lm-TabBar-tabCloseIcon
  > :not(:hover)
  > .jp-icon3[fill] {
  fill: none;
}

.lm-DockPanel-tabBar
  .lm-TabBar-tab.lm-mod-closable.jp-mod-dirty
  > .lm-TabBar-tabCloseIcon
  > :not(:hover)
  > .jp-icon-busy[fill] {
  fill: var(--jp-inverse-layout-color3);
}

/* stylelint-enable selector-max-class, selector-max-compound-selectors */

/* CSS for icons in status bar */
#jp-main-statusbar .jp-mod-selected .jp-icon-selectable[fill] {
  fill: #fff;
}

#jp-main-statusbar .jp-mod-selected .jp-icon-selectable-inverse[fill] {
  fill: var(--jp-brand-color1);
}

/* special handling for splash icon CSS. While the theme CSS reloads during
   splash, the splash icon can loose theming. To prevent that, we set a
   default for its color variable */
:root {
  --jp-warn-color0: var(--md-orange-700);
}

/* not sure what to do with this one, used in filebrowser listing */
.jp-DragIcon {
  margin-right: 4px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/**
 * Support for alt colors for icons as inline SVG HTMLElements
 */

/* alt recolor the primary elements of an icon */
.jp-icon-alt .jp-icon0[fill] {
  fill: var(--jp-layout-color0);
}

.jp-icon-alt .jp-icon1[fill] {
  fill: var(--jp-layout-color1);
}

.jp-icon-alt .jp-icon2[fill] {
  fill: var(--jp-layout-color2);
}

.jp-icon-alt .jp-icon3[fill] {
  fill: var(--jp-layout-color3);
}

.jp-icon-alt .jp-icon4[fill] {
  fill: var(--jp-layout-color4);
}

.jp-icon-alt .jp-icon0[stroke] {
  stroke: var(--jp-layout-color0);
}

.jp-icon-alt .jp-icon1[stroke] {
  stroke: var(--jp-layout-color1);
}

.jp-icon-alt .jp-icon2[stroke] {
  stroke: var(--jp-layout-color2);
}

.jp-icon-alt .jp-icon3[stroke] {
  stroke: var(--jp-layout-color3);
}

.jp-icon-alt .jp-icon4[stroke] {
  stroke: var(--jp-layout-color4);
}

/* alt recolor the accent elements of an icon */
.jp-icon-alt .jp-icon-accent0[fill] {
  fill: var(--jp-inverse-layout-color0);
}

.jp-icon-alt .jp-icon-accent1[fill] {
  fill: var(--jp-inverse-layout-color1);
}

.jp-icon-alt .jp-icon-accent2[fill] {
  fill: var(--jp-inverse-layout-color2);
}

.jp-icon-alt .jp-icon-accent3[fill] {
  fill: var(--jp-inverse-layout-color3);
}

.jp-icon-alt .jp-icon-accent4[fill] {
  fill: var(--jp-inverse-layout-color4);
}

.jp-icon-alt .jp-icon-accent0[stroke] {
  stroke: var(--jp-inverse-layout-color0);
}

.jp-icon-alt .jp-icon-accent1[stroke] {
  stroke: var(--jp-inverse-layout-color1);
}

.jp-icon-alt .jp-icon-accent2[stroke] {
  stroke: var(--jp-inverse-layout-color2);
}

.jp-icon-alt .jp-icon-accent3[stroke] {
  stroke: var(--jp-inverse-layout-color3);
}

.jp-icon-alt .jp-icon-accent4[stroke] {
  stroke: var(--jp-inverse-layout-color4);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-icon-hoverShow:not(:hover) .jp-icon-hoverShow-content {
  display: none !important;
}

/**
 * Support for hover colors for icons as inline SVG HTMLElements
 */

/**
 * regular colors
 */

/* recolor the primary elements of an icon */
.jp-icon-hover :hover .jp-icon0-hover[fill] {
  fill: var(--jp-inverse-layout-color0);
}

.jp-icon-hover :hover .jp-icon1-hover[fill] {
  fill: var(--jp-inverse-layout-color1);
}

.jp-icon-hover :hover .jp-icon2-hover[fill] {
  fill: var(--jp-inverse-layout-color2);
}

.jp-icon-hover :hover .jp-icon3-hover[fill] {
  fill: var(--jp-inverse-layout-color3);
}

.jp-icon-hover :hover .jp-icon4-hover[fill] {
  fill: var(--jp-inverse-layout-color4);
}

.jp-icon-hover :hover .jp-icon0-hover[stroke] {
  stroke: var(--jp-inverse-layout-color0);
}

.jp-icon-hover :hover .jp-icon1-hover[stroke] {
  stroke: var(--jp-inverse-layout-color1);
}

.jp-icon-hover :hover .jp-icon2-hover[stroke] {
  stroke: var(--jp-inverse-layout-color2);
}

.jp-icon-hover :hover .jp-icon3-hover[stroke] {
  stroke: var(--jp-inverse-layout-color3);
}

.jp-icon-hover :hover .jp-icon4-hover[stroke] {
  stroke: var(--jp-inverse-layout-color4);
}

/* recolor the accent elements of an icon */
.jp-icon-hover :hover .jp-icon-accent0-hover[fill] {
  fill: var(--jp-layout-color0);
}

.jp-icon-hover :hover .jp-icon-accent1-hover[fill] {
  fill: var(--jp-layout-color1);
}

.jp-icon-hover :hover .jp-icon-accent2-hover[fill] {
  fill: var(--jp-layout-color2);
}

.jp-icon-hover :hover .jp-icon-accent3-hover[fill] {
  fill: var(--jp-layout-color3);
}

.jp-icon-hover :hover .jp-icon-accent4-hover[fill] {
  fill: var(--jp-layout-color4);
}

.jp-icon-hover :hover .jp-icon-accent0-hover[stroke] {
  stroke: var(--jp-layout-color0);
}

.jp-icon-hover :hover .jp-icon-accent1-hover[stroke] {
  stroke: var(--jp-layout-color1);
}

.jp-icon-hover :hover .jp-icon-accent2-hover[stroke] {
  stroke: var(--jp-layout-color2);
}

.jp-icon-hover :hover .jp-icon-accent3-hover[stroke] {
  stroke: var(--jp-layout-color3);
}

.jp-icon-hover :hover .jp-icon-accent4-hover[stroke] {
  stroke: var(--jp-layout-color4);
}

/* set the color of an icon to transparent */
.jp-icon-hover :hover .jp-icon-none-hover[fill] {
  fill: none;
}

.jp-icon-hover :hover .jp-icon-none-hover[stroke] {
  stroke: none;
}

/**
 * inverse colors
 */

/* inverse recolor the primary elements of an icon */
.jp-icon-hover.jp-icon-alt :hover .jp-icon0-hover[fill] {
  fill: var(--jp-layout-color0);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon1-hover[fill] {
  fill: var(--jp-layout-color1);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon2-hover[fill] {
  fill: var(--jp-layout-color2);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon3-hover[fill] {
  fill: var(--jp-layout-color3);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon4-hover[fill] {
  fill: var(--jp-layout-color4);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon0-hover[stroke] {
  stroke: var(--jp-layout-color0);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon1-hover[stroke] {
  stroke: var(--jp-layout-color1);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon2-hover[stroke] {
  stroke: var(--jp-layout-color2);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon3-hover[stroke] {
  stroke: var(--jp-layout-color3);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon4-hover[stroke] {
  stroke: var(--jp-layout-color4);
}

/* inverse recolor the accent elements of an icon */
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent0-hover[fill] {
  fill: var(--jp-inverse-layout-color0);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent1-hover[fill] {
  fill: var(--jp-inverse-layout-color1);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent2-hover[fill] {
  fill: var(--jp-inverse-layout-color2);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent3-hover[fill] {
  fill: var(--jp-inverse-layout-color3);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent4-hover[fill] {
  fill: var(--jp-inverse-layout-color4);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent0-hover[stroke] {
  stroke: var(--jp-inverse-layout-color0);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent1-hover[stroke] {
  stroke: var(--jp-inverse-layout-color1);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent2-hover[stroke] {
  stroke: var(--jp-inverse-layout-color2);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent3-hover[stroke] {
  stroke: var(--jp-inverse-layout-color3);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent4-hover[stroke] {
  stroke: var(--jp-inverse-layout-color4);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-IFrame {
  width: 100%;
  height: 100%;
}

.jp-IFrame > iframe {
  border: none;
}

/*
When drag events occur, `lm-mod-override-cursor` is added to the body.
Because iframes steal all cursor events, the following two rules are necessary
to suppress pointer events while resize drags are occurring. There may be a
better solution to this problem.
*/
body.lm-mod-override-cursor .jp-IFrame {
  position: relative;
}

body.lm-mod-override-cursor .jp-IFrame::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: transparent;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2016, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-HoverBox {
  position: fixed;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-FormGroup-content fieldset {
  border: none;
  padding: 0;
  min-width: 0;
  width: 100%;
}

/* stylelint-disable selector-max-type */

.jp-FormGroup-content fieldset .jp-inputFieldWrapper input,
.jp-FormGroup-content fieldset .jp-inputFieldWrapper select,
.jp-FormGroup-content fieldset .jp-inputFieldWrapper textarea {
  font-size: var(--jp-content-font-size2);
  border-color: var(--jp-input-border-color);
  border-style: solid;
  border-radius: var(--jp-border-radius);
  border-width: 1px;
  padding: 6px 8px;
  background: none;
  color: var(--jp-ui-font-color0);
  height: inherit;
}

.jp-FormGroup-content fieldset input[type='checkbox'] {
  position: relative;
  top: 2px;
  margin-left: 0;
}

.jp-FormGroup-content button.jp-mod-styled {
  cursor: pointer;
}

.jp-FormGroup-content .checkbox label {
  cursor: pointer;
  font-size: var(--jp-content-font-size1);
}

.jp-FormGroup-content .jp-root > fieldset > legend {
  display: none;
}

.jp-FormGroup-content .jp-root > fieldset > p {
  display: none;
}

/** copy of `input.jp-mod-styled:focus` style */
.jp-FormGroup-content fieldset input:focus,
.jp-FormGroup-content fieldset select:focus {
  -moz-outline-radius: unset;
  outline: var(--jp-border-width) solid var(--md-blue-500);
  outline-offset: -1px;
  box-shadow: inset 0 0 4px var(--md-blue-300);
}

.jp-FormGroup-content fieldset input:hover:not(:focus),
.jp-FormGroup-content fieldset select:hover:not(:focus) {
  background-color: var(--jp-border-color2);
}

/* stylelint-enable selector-max-type */

.jp-FormGroup-content .checkbox .field-description {
  /* Disable default description field for checkbox:
   because other widgets do not have description fields,
   we add descriptions to each widget on the field level.
  */
  display: none;
}

.jp-FormGroup-content #root__description {
  display: none;
}

.jp-FormGroup-content .jp-modifiedIndicator {
  width: 5px;
  background-color: var(--jp-brand-color2);
  margin-top: 0;
  margin-left: calc(var(--jp-private-settingeditor-modifier-indent) * -1);
  flex-shrink: 0;
}

.jp-FormGroup-content .jp-modifiedIndicator.jp-errorIndicator {
  background-color: var(--jp-error-color0);
  margin-right: 0.5em;
}

/* RJSF ARRAY style */

.jp-arrayFieldWrapper legend {
  font-size: var(--jp-content-font-size2);
  color: var(--jp-ui-font-color0);
  flex-basis: 100%;
  padding: 4px 0;
  font-weight: var(--jp-content-heading-font-weight);
  border-bottom: 1px solid var(--jp-border-color2);
}

.jp-arrayFieldWrapper .field-description {
  padding: 4px 0;
  white-space: pre-wrap;
}

.jp-arrayFieldWrapper .array-item {
  width: 100%;
  border: 1px solid var(--jp-border-color2);
  border-radius: 4px;
  margin: 4px;
}

.jp-ArrayOperations {
  display: flex;
  margin-left: 8px;
}

.jp-ArrayOperationsButton {
  margin: 2px;
}

.jp-ArrayOperationsButton .jp-icon3[fill] {
  fill: var(--jp-ui-font-color0);
}

button.jp-ArrayOperationsButton.jp-mod-styled:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}

/* RJSF form validation error */

.jp-FormGroup-content .validationErrors {
  color: var(--jp-error-color0);
}

/* Hide panel level error as duplicated the field level error */
.jp-FormGroup-content .panel.errors {
  display: none;
}

/* RJSF normal content (settings-editor) */

.jp-FormGroup-contentNormal {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
}

.jp-FormGroup-contentNormal .jp-FormGroup-contentItem {
  margin-left: 7px;
  color: var(--jp-ui-font-color0);
}

.jp-FormGroup-contentNormal .jp-FormGroup-description {
  flex-basis: 100%;
  padding: 4px 7px;
}

.jp-FormGroup-contentNormal .jp-FormGroup-default {
  flex-basis: 100%;
  padding: 4px 7px;
}

.jp-FormGroup-contentNormal .jp-FormGroup-fieldLabel {
  font-size: var(--jp-content-font-size1);
  font-weight: normal;
  min-width: 120px;
}

.jp-FormGroup-contentNormal fieldset:not(:first-child) {
  margin-left: 7px;
}

.jp-FormGroup-contentNormal .field-array-of-string .array-item {
  /* Display `jp-ArrayOperations` buttons side-by-side with content except
    for small screens where flex-wrap will place them one below the other.
  */
  display: flex;
  align-items: center;
  flex-wrap: wrap;
}

.jp-FormGroup-contentNormal .jp-objectFieldWrapper .form-group {
  padding: 2px 8px 2px var(--jp-private-settingeditor-modifier-indent);
  margin-top: 2px;
}

/* RJSF compact content (metadata-form) */

.jp-FormGroup-content.jp-FormGroup-contentCompact {
  width: 100%;
}

.jp-FormGroup-contentCompact .form-group {
  display: flex;
  padding: 0.5em 0.2em 0.5em 0;
}

.jp-FormGroup-contentCompact
  .jp-FormGroup-compactTitle
  .jp-FormGroup-description {
  font-size: var(--jp-ui-font-size1);
  color: var(--jp-ui-font-color2);
}

.jp-FormGroup-contentCompact .jp-FormGroup-fieldLabel {
  padding-bottom: 0.3em;
}

.jp-FormGroup-contentCompact .jp-inputFieldWrapper .form-control {
  width: 100%;
  box-sizing: border-box;
}

.jp-FormGroup-contentCompact .jp-arrayFieldWrapper .jp-FormGroup-compactTitle {
  padding-bottom: 7px;
}

.jp-FormGroup-contentCompact
  .jp-objectFieldWrapper
  .jp-objectFieldWrapper
  .form-group {
  padding: 2px 8px 2px var(--jp-private-settingeditor-modifier-indent);
  margin-top: 2px;
}

.jp-FormGroup-contentCompact ul.error-detail {
  margin-block-start: 0.5em;
  margin-block-end: 0.5em;
  padding-inline-start: 1em;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

.jp-SidePanel {
  display: flex;
  flex-direction: column;
  min-width: var(--jp-sidebar-min-width);
  overflow-y: auto;
  color: var(--jp-ui-font-color1);
  background: var(--jp-layout-color1);
  font-size: var(--jp-ui-font-size1);
}

.jp-SidePanel-header {
  flex: 0 0 auto;
  display: flex;
  border-bottom: var(--jp-border-width) solid var(--jp-border-color2);
  font-size: var(--jp-ui-font-size0);
  font-weight: 600;
  letter-spacing: 1px;
  margin: 0;
  padding: 2px;
  text-transform: uppercase;
}

.jp-SidePanel-toolbar {
  flex: 0 0 auto;
}

.jp-SidePanel-content {
  flex: 1 1 auto;
}

.jp-SidePanel-toolbar,
.jp-AccordionPanel-toolbar {
  height: var(--jp-private-toolbar-height);
}

.jp-SidePanel-toolbar.jp-Toolbar-micro {
  display: none;
}

.lm-AccordionPanel .jp-AccordionPanel-title {
  box-sizing: border-box;
  line-height: 25px;
  margin: 0;
  display: flex;
  align-items: center;
  background: var(--jp-layout-color1);
  color: var(--jp-ui-font-color1);
  border-bottom: var(--jp-border-width) solid var(--jp-toolbar-border-color);
  box-shadow: var(--jp-toolbar-box-shadow);
  font-size: var(--jp-ui-font-size0);
}

.jp-AccordionPanel-title {
  cursor: pointer;
  user-select: none;
  -moz-user-select: none;
  -webkit-user-select: none;
  text-transform: uppercase;
}

.lm-AccordionPanel[data-orientation='horizontal'] > .jp-AccordionPanel-title {
  /* Title is rotated for horizontal accordion panel using CSS */
  display: block;
  transform-origin: top left;
  transform: rotate(-90deg) translate(-100%);
}

.jp-AccordionPanel-title .lm-AccordionPanel-titleLabel {
  user-select: none;
  text-overflow: ellipsis;
  white-space: nowrap;
  overflow: hidden;
}

.jp-AccordionPanel-title .lm-AccordionPanel-titleCollapser {
  transform: rotate(-90deg);
  margin: auto 0;
  height: 16px;
}

.jp-AccordionPanel-title.lm-mod-expanded .lm-AccordionPanel-titleCollapser {
  transform: rotate(0deg);
}

.lm-AccordionPanel .jp-AccordionPanel-toolbar {
  background: none;
  box-shadow: none;
  border: none;
  margin-left: auto;
}

.lm-AccordionPanel .lm-SplitPanel-handle:hover {
  background: var(--jp-layout-color3);
}

.jp-text-truncated {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2017, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-Spinner {
  position: absolute;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 10;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background: var(--jp-layout-color0);
  outline: none;
}

.jp-SpinnerContent {
  font-size: 10px;
  margin: 50px auto;
  text-indent: -9999em;
  width: 3em;
  height: 3em;
  border-radius: 50%;
  background: var(--jp-brand-color3);
  background: linear-gradient(
    to right,
    #f37626 10%,
    rgba(255, 255, 255, 0) 42%
  );
  position: relative;
  animation: load3 1s infinite linear, fadeIn 1s;
}

.jp-SpinnerContent::before {
  width: 50%;
  height: 50%;
  background: #f37626;
  border-radius: 100% 0 0;
  position: absolute;
  top: 0;
  left: 0;
  content: '';
}

.jp-SpinnerContent::after {
  background: var(--jp-layout-color0);
  width: 75%;
  height: 75%;
  border-radius: 50%;
  content: '';
  margin: auto;
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
}

@keyframes fadeIn {
  0% {
    opacity: 0;
  }

  100% {
    opacity: 1;
  }
}

@keyframes load3 {
  0% {
    transform: rotate(0deg);
  }

  100% {
    transform: rotate(360deg);
  }
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2017, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

button.jp-mod-styled {
  font-size: var(--jp-ui-font-size1);
  color: var(--jp-ui-font-color0);
  border: none;
  box-sizing: border-box;
  text-align: center;
  line-height: 32px;
  height: 32px;
  padding: 0 12px;
  letter-spacing: 0.8px;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}

input.jp-mod-styled {
  background: var(--jp-input-background);
  height: 28px;
  box-sizing: border-box;
  border: var(--jp-border-width) solid var(--jp-border-color1);
  padding-left: 7px;
  padding-right: 7px;
  font-size: var(--jp-ui-font-size2);
  color: var(--jp-ui-font-color0);
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}

input[type='checkbox'].jp-mod-styled {
  appearance: checkbox;
  -webkit-appearance: checkbox;
  -moz-appearance: checkbox;
  height: auto;
}

input.jp-mod-styled:focus {
  border: var(--jp-border-width) solid var(--md-blue-500);
  box-shadow: inset 0 0 4px var(--md-blue-300);
}

.jp-select-wrapper {
  display: flex;
  position: relative;
  flex-direction: column;
  padding: 1px;
  background-color: var(--jp-layout-color1);
  box-sizing: border-box;
  margin-bottom: 12px;
}

.jp-select-wrapper:not(.multiple) {
  height: 28px;
}

.jp-select-wrapper.jp-mod-focused select.jp-mod-styled {
  border: var(--jp-border-width) solid var(--jp-input-active-border-color);
  box-shadow: var(--jp-input-box-shadow);
  background-color: var(--jp-input-active-background);
}

select.jp-mod-styled:hover {
  cursor: pointer;
  color: var(--jp-ui-font-color0);
  background-color: var(--jp-input-hover-background);
  box-shadow: inset 0 0 1px rgba(0, 0, 0, 0.5);
}

select.jp-mod-styled {
  flex: 1 1 auto;
  width: 100%;
  font-size: var(--jp-ui-font-size2);
  background: var(--jp-input-background);
  color: var(--jp-ui-font-color0);
  padding: 0 25px 0 8px;
  border: var(--jp-border-width) solid var(--jp-input-border-color);
  border-radius: 0;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}

select.jp-mod-styled:not([multiple]) {
  height: 32px;
}

select.jp-mod-styled[multiple] {
  max-height: 200px;
  overflow-y: auto;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-switch {
  display: flex;
  align-items: center;
  padding-left: 4px;
  padding-right: 4px;
  font-size: var(--jp-ui-font-size1);
  background-color: transparent;
  color: var(--jp-ui-font-color1);
  border: none;
  height: 20px;
}

.jp-switch:hover {
  background-color: var(--jp-layout-color2);
}

.jp-switch-label {
  margin-right: 5px;
  font-family: var(--jp-ui-font-family);
}

.jp-switch-track {
  cursor: pointer;
  background-color: var(--jp-switch-color, var(--jp-border-color1));
  -webkit-transition: 0.4s;
  transition: 0.4s;
  border-radius: 34px;
  height: 16px;
  width: 35px;
  position: relative;
}

.jp-switch-track::before {
  content: '';
  position: absolute;
  height: 10px;
  width: 10px;
  margin: 3px;
  left: 0;
  background-color: var(--jp-ui-inverse-font-color1);
  -webkit-transition: 0.4s;
  transition: 0.4s;
  border-radius: 50%;
}

.jp-switch[aria-checked='true'] .jp-switch-track {
  background-color: var(--jp-switch-true-position-color, var(--jp-warn-color0));
}

.jp-switch[aria-checked='true'] .jp-switch-track::before {
  /* track width (35) - margins (3 + 3) - thumb width (10) */
  left: 19px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2016, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

:root {
  --jp-private-toolbar-height: calc(
    28px + var(--jp-border-width)
  ); /* leave 28px for content */
}

.jp-Toolbar {
  color: var(--jp-ui-font-color1);
  flex: 0 0 auto;
  display: flex;
  flex-direction: row;
  border-bottom: var(--jp-border-width) solid var(--jp-toolbar-border-color);
  box-shadow: var(--jp-toolbar-box-shadow);
  background: var(--jp-toolbar-background);
  min-height: var(--jp-toolbar-micro-height);
  padding: 2px;
  z-index: 8;
  overflow-x: hidden;
}

/* Toolbar items */

.jp-Toolbar > .jp-Toolbar-item.jp-Toolbar-spacer {
  flex-grow: 1;
  flex-shrink: 1;
}

.jp-Toolbar-item.jp-Toolbar-kernelStatus {
  display: inline-block;
  width: 32px;
  background-repeat: no-repeat;
  background-position: center;
  background-size: 16px;
}

.jp-Toolbar > .jp-Toolbar-item {
  flex: 0 0 auto;
  display: flex;
  padding-left: 1px;
  padding-right: 1px;
  font-size: var(--jp-ui-font-size1);
  line-height: var(--jp-private-toolbar-height);
  height: 100%;
}

/* Toolbar buttons */

/* This is the div we use to wrap the react component into a Widget */
div.jp-ToolbarButton {
  color: transparent;
  border: none;
  box-sizing: border-box;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
  padding: 0;
  margin: 0;
}

button.jp-ToolbarButtonComponent {
  background: var(--jp-layout-color1);
  border: none;
  box-sizing: border-box;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
  padding: 0 6px;
  margin: 0;
  height: 24px;
  border-radius: var(--jp-border-radius);
  display: flex;
  align-items: center;
  text-align: center;
  font-size: 14px;
  min-width: unset;
  min-height: unset;
}

button.jp-ToolbarButtonComponent:disabled {
  opacity: 0.4;
}

button.jp-ToolbarButtonComponent > span {
  padding: 0;
  flex: 0 0 auto;
}

button.jp-ToolbarButtonComponent .jp-ToolbarButtonComponent-label {
  font-size: var(--jp-ui-font-size1);
  line-height: 100%;
  padding-left: 2px;
  color: var(--jp-ui-font-color1);
  font-family: var(--jp-ui-font-family);
}

#jp-main-dock-panel[data-mode='single-document']
  .jp-MainAreaWidget
  > .jp-Toolbar.jp-Toolbar-micro {
  padding: 0;
  min-height: 0;
}

#jp-main-dock-panel[data-mode='single-document']
  .jp-MainAreaWidget
  > .jp-Toolbar {
  border: none;
  box-shadow: none;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

.jp-WindowedPanel-outer {
  position: relative;
  overflow-y: auto;
}

.jp-WindowedPanel-inner {
  position: relative;
}

.jp-WindowedPanel-window {
  position: absolute;
  left: 0;
  right: 0;
  overflow: visible;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/* Sibling imports */

body {
  color: var(--jp-ui-font-color1);
  font-size: var(--jp-ui-font-size1);
}

/* Disable native link decoration styles everywhere outside of dialog boxes */
a {
  text-decoration: unset;
  color: unset;
}

a:hover {
  text-decoration: unset;
  color: unset;
}

/* Accessibility for links inside dialog box text */
.jp-Dialog-content a {
  text-decoration: revert;
  color: var(--jp-content-link-color);
}

.jp-Dialog-content a:hover {
  text-decoration: revert;
}

/* Styles for ui-components */
.jp-Button {
  color: var(--jp-ui-font-color2);
  border-radius: var(--jp-border-radius);
  padding: 0 12px;
  font-size: var(--jp-ui-font-size1);

  /* Copy from blueprint 3 */
  display: inline-flex;
  flex-direction: row;
  border: none;
  cursor: pointer;
  align-items: center;
  justify-content: center;
  text-align: left;
  vertical-align: middle;
  min-height: 30px;
  min-width: 30px;
}

.jp-Button:disabled {
  cursor: not-allowed;
}

.jp-Button:empty {
  padding: 0 !important;
}

.jp-Button.jp-mod-small {
  min-height: 24px;
  min-width: 24px;
  font-size: 12px;
  padding: 0 7px;
}

/* Use our own theme for hover styles */
.jp-Button.jp-mod-minimal:hover {
  background-color: var(--jp-layout-color2);
}

.jp-Button.jp-mod-minimal {
  background: none;
}

.jp-InputGroup {
  display: block;
  position: relative;
}

.jp-InputGroup input {
  box-sizing: border-box;
  border: none;
  border-radius: 0;
  background-color: transparent;
  color: var(--jp-ui-font-color0);
  box-shadow: inset 0 0 0 var(--jp-border-width) var(--jp-input-border-color);
  padding-bottom: 0;
  padding-top: 0;
  padding-left: 10px;
  padding-right: 28px;
  position: relative;
  width: 100%;
  -webkit-appearance: none;
  -moz-appearance: none;
  appearance: none;
  font-size: 14px;
  font-weight: 400;
  height: 30px;
  line-height: 30px;
  outline: none;
  vertical-align: middle;
}

.jp-InputGroup input:focus {
  box-shadow: inset 0 0 0 var(--jp-border-width)
      var(--jp-input-active-box-shadow-color),
    inset 0 0 0 3px var(--jp-input-active-box-shadow-color);
}

.jp-InputGroup input:disabled {
  cursor: not-allowed;
  resize: block;
  background-color: var(--jp-layout-color2);
  color: var(--jp-ui-font-color2);
}

.jp-InputGroup input:disabled ~ span {
  cursor: not-allowed;
  color: var(--jp-ui-font-color2);
}

.jp-InputGroup input::placeholder,
input::placeholder {
  color: var(--jp-ui-font-color2);
}

.jp-InputGroupAction {
  position: absolute;
  bottom: 1px;
  right: 0;
  padding: 6px;
}

.jp-HTMLSelect.jp-DefaultStyle select {
  background-color: initial;
  border: none;
  border-radius: 0;
  box-shadow: none;
  color: var(--jp-ui-font-color0);
  display: block;
  font-size: var(--jp-ui-font-size1);
  font-family: var(--jp-ui-font-family);
  height: 24px;
  line-height: 14px;
  padding: 0 25px 0 10px;
  text-align: left;
  -moz-appearance: none;
  -webkit-appearance: none;
}

.jp-HTMLSelect.jp-DefaultStyle select:disabled {
  background-color: var(--jp-layout-color2);
  color: var(--jp-ui-font-color2);
  cursor: not-allowed;
  resize: block;
}

.jp-HTMLSelect.jp-DefaultStyle select:disabled ~ span {
  cursor: not-allowed;
}

/* Use our own theme for hover and option styles */
/* stylelint-disable-next-line selector-max-type */
.jp-HTMLSelect.jp-DefaultStyle select:hover,
.jp-HTMLSelect.jp-DefaultStyle select > option {
  background-color: var(--jp-layout-color2);
  color: var(--jp-ui-font-color0);
}

select {
  box-sizing: border-box;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Styles
|----------------------------------------------------------------------------*/

.jp-StatusBar-Widget {
  display: flex;
  align-items: center;
  background: var(--jp-layout-color2);
  min-height: var(--jp-statusbar-height);
  justify-content: space-between;
  padding: 0 10px;
}

.jp-StatusBar-Left {
  display: flex;
  align-items: center;
  flex-direction: row;
}

.jp-StatusBar-Middle {
  display: flex;
  align-items: center;
}

.jp-StatusBar-Right {
  display: flex;
  align-items: center;
  flex-direction: row-reverse;
}

.jp-StatusBar-Item {
  max-height: var(--jp-statusbar-height);
  margin: 0 2px;
  height: var(--jp-statusbar-height);
  white-space: nowrap;
  text-overflow: ellipsis;
  color: var(--jp-ui-font-color1);
  padding: 0 6px;
}

.jp-mod-highlighted:hover {
  background-color: var(--jp-layout-color3);
}

.jp-mod-clicked {
  background-color: var(--jp-brand-color1);
}

.jp-mod-clicked:hover {
  background-color: var(--jp-brand-color0);
}

.jp-mod-clicked .jp-StatusBar-TextItem {
  color: var(--jp-ui-inverse-font-color1);
}

.jp-StatusBar-HoverItem {
  box-shadow: '0px 4px 4px rgba(0, 0, 0, 0.25)';
}

.jp-StatusBar-TextItem {
  font-size: var(--jp-ui-font-size1);
  font-family: var(--jp-ui-font-family);
  line-height: 24px;
  color: var(--jp-ui-font-color1);
}

.jp-StatusBar-GroupItem {
  display: flex;
  align-items: center;
  flex-direction: row;
}

.jp-Statusbar-ProgressCircle svg {
  display: block;
  margin: 0 auto;
  width: 16px;
  height: 24px;
  align-self: normal;
}

.jp-Statusbar-ProgressCircle path {
  fill: var(--jp-inverse-layout-color3);
}

.jp-Statusbar-ProgressBar-progress-bar {
  height: 10px;
  width: 100px;
  border: solid 0.25px var(--jp-brand-color2);
  border-radius: 3px;
  overflow: hidden;
  align-self: center;
}

.jp-Statusbar-ProgressBar-progress-bar > div {
  background-color: var(--jp-brand-color2);
  background-image: linear-gradient(
    -45deg,
    rgba(255, 255, 255, 0.2) 25%,
    transparent 25%,
    transparent 50%,
    rgba(255, 255, 255, 0.2) 50%,
    rgba(255, 255, 255, 0.2) 75%,
    transparent 75%,
    transparent
  );
  background-size: 40px 40px;
  float: left;
  width: 0%;
  height: 100%;
  font-size: 12px;
  line-height: 14px;
  color: #fff;
  text-align: center;
  animation: jp-Statusbar-ExecutionTime-progress-bar 2s linear infinite;
}

.jp-Statusbar-ProgressBar-progress-bar p {
  color: var(--jp-ui-font-color1);
  font-family: var(--jp-ui-font-family);
  font-size: var(--jp-ui-font-size1);
  line-height: 10px;
  width: 100px;
}

@keyframes jp-Statusbar-ExecutionTime-progress-bar {
  0% {
    background-position: 0 0;
  }

  100% {
    background-position: 40px 40px;
  }
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Variables
|----------------------------------------------------------------------------*/

:root {
  --jp-private-commandpalette-search-height: 28px;
}

/*-----------------------------------------------------------------------------
| Overall styles
|----------------------------------------------------------------------------*/

.lm-CommandPalette {
  padding-bottom: 0;
  color: var(--jp-ui-font-color1);
  background: var(--jp-layout-color1);

  /* This is needed so that all font sizing of children done in ems is
   * relative to this base size */
  font-size: var(--jp-ui-font-size1);
}

/*-----------------------------------------------------------------------------
| Modal variant
|----------------------------------------------------------------------------*/

.jp-ModalCommandPalette {
  position: absolute;
  z-index: 10000;
  top: 38px;
  left: 30%;
  margin: 0;
  padding: 4px;
  width: 40%;
  box-shadow: var(--jp-elevation-z4);
  border-radius: 4px;
  background: var(--jp-layout-color0);
}

.jp-ModalCommandPalette .lm-CommandPalette {
  max-height: 40vh;
}

.jp-ModalCommandPalette .lm-CommandPalette .lm-close-icon::after {
  display: none;
}

.jp-ModalCommandPalette .lm-CommandPalette .lm-CommandPalette-header {
  display: none;
}

.jp-ModalCommandPalette .lm-CommandPalette .lm-CommandPalette-item {
  margin-left: 4px;
  margin-right: 4px;
}

.jp-ModalCommandPalette
  .lm-CommandPalette
  .lm-CommandPalette-item.lm-mod-disabled {
  display: none;
}

/*-----------------------------------------------------------------------------
| Search
|----------------------------------------------------------------------------*/

.lm-CommandPalette-search {
  padding: 4px;
  background-color: var(--jp-layout-color1);
  z-index: 2;
}

.lm-CommandPalette-wrapper {
  overflow: overlay;
  padding: 0 9px;
  background-color: var(--jp-input-active-background);
  height: 30px;
  box-shadow: inset 0 0 0 var(--jp-border-width) var(--jp-input-border-color);
}

.lm-CommandPalette.lm-mod-focused .lm-CommandPalette-wrapper {
  box-shadow: inset 0 0 0 1px var(--jp-input-active-box-shadow-color),
    inset 0 0 0 3px var(--jp-input-active-box-shadow-color);
}

.jp-SearchIconGroup {
  color: white;
  background-color: var(--jp-brand-color1);
  position: absolute;
  top: 4px;
  right: 4px;
  padding: 5px 5px 1px;
}

.jp-SearchIconGroup svg {
  height: 20px;
  width: 20px;
}

.jp-SearchIconGroup .jp-icon3[fill] {
  fill: var(--jp-layout-color0);
}

.lm-CommandPalette-input {
  background: transparent;
  width: calc(100% - 18px);
  float: left;
  border: none;
  outline: none;
  font-size: var(--jp-ui-font-size1);
  color: var(--jp-ui-font-color0);
  line-height: var(--jp-private-commandpalette-search-height);
}

.lm-CommandPalette-input::-webkit-input-placeholder,
.lm-CommandPalette-input::-moz-placeholder,
.lm-CommandPalette-input:-ms-input-placeholder {
  color: var(--jp-ui-font-color2);
  font-size: var(--jp-ui-font-size1);
}

/*-----------------------------------------------------------------------------
| Results
|----------------------------------------------------------------------------*/

.lm-CommandPalette-header:first-child {
  margin-top: 0;
}

.lm-CommandPalette-header {
  border-bottom: solid var(--jp-border-width) var(--jp-border-color2);
  color: var(--jp-ui-font-color1);
  cursor: pointer;
  display: flex;
  font-size: var(--jp-ui-font-size0);
  font-weight: 600;
  letter-spacing: 1px;
  margin-top: 8px;
  padding: 8px 0 8px 12px;
  text-transform: uppercase;
}

.lm-CommandPalette-header.lm-mod-active {
  background: var(--jp-layout-color2);
}

.lm-CommandPalette-header > mark {
  background-color: transparent;
  font-weight: bold;
  color: var(--jp-ui-font-color1);
}

.lm-CommandPalette-item {
  padding: 4px 12px 4px 4px;
  color: var(--jp-ui-font-color1);
  font-size: var(--jp-ui-font-size1);
  font-weight: 400;
  display: flex;
}

.lm-CommandPalette-item.lm-mod-disabled {
  color: var(--jp-ui-font-color2);
}

.lm-CommandPalette-item.lm-mod-active {
  color: var(--jp-ui-inverse-font-color1);
  background: var(--jp-brand-color1);
}

.lm-CommandPalette-item.lm-mod-active .lm-CommandPalette-itemLabel > mark {
  color: var(--jp-ui-inverse-font-color0);
}

.lm-CommandPalette-item.lm-mod-active .jp-icon-selectable[fill] {
  fill: var(--jp-layout-color0);
}

.lm-CommandPalette-item.lm-mod-active:hover:not(.lm-mod-disabled) {
  color: var(--jp-ui-inverse-font-color1);
  background: var(--jp-brand-color1);
}

.lm-CommandPalette-item:hover:not(.lm-mod-active):not(.lm-mod-disabled) {
  background: var(--jp-layout-color2);
}

.lm-CommandPalette-itemContent {
  overflow: hidden;
}

.lm-CommandPalette-itemLabel > mark {
  color: var(--jp-ui-font-color0);
  background-color: transparent;
  font-weight: bold;
}

.lm-CommandPalette-item.lm-mod-disabled mark {
  color: var(--jp-ui-font-color2);
}

.lm-CommandPalette-item .lm-CommandPalette-itemIcon {
  margin: 0 4px 0 0;
  position: relative;
  width: 16px;
  top: 2px;
  flex: 0 0 auto;
}

.lm-CommandPalette-item.lm-mod-disabled .lm-CommandPalette-itemIcon {
  opacity: 0.6;
}

.lm-CommandPalette-item .lm-CommandPalette-itemShortcut {
  flex: 0 0 auto;
}

.lm-CommandPalette-itemCaption {
  display: none;
}

.lm-CommandPalette-content {
  background-color: var(--jp-layout-color1);
}

.lm-CommandPalette-content:empty::after {
  content: 'No results';
  margin: auto;
  margin-top: 20px;
  width: 100px;
  display: block;
  font-size: var(--jp-ui-font-size2);
  font-family: var(--jp-ui-font-family);
  font-weight: lighter;
}

.lm-CommandPalette-emptyMessage {
  text-align: center;
  margin-top: 24px;
  line-height: 1.32;
  padding: 0 8px;
  color: var(--jp-content-font-color3);
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2017, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-Dialog {
  position: absolute;
  z-index: 10000;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  top: 0;
  left: 0;
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  background: var(--jp-dialog-background);
}

.jp-Dialog-content {
  display: flex;
  flex-direction: column;
  margin-left: auto;
  margin-right: auto;
  background: var(--jp-layout-color1);
  padding: 24px 24px 12px;
  min-width: 300px;
  min-height: 150px;
  max-width: 1000px;
  max-height: 500px;
  box-sizing: border-box;
  box-shadow: var(--jp-elevation-z20);
  word-wrap: break-word;
  border-radius: var(--jp-border-radius);

  /* This is needed so that all font sizing of children done in ems is
   * relative to this base size */
  font-size: var(--jp-ui-font-size1);
  color: var(--jp-ui-font-color1);
  resize: both;
}

.jp-Dialog-content.jp-Dialog-content-small {
  max-width: 500px;
}

.jp-Dialog-button {
  overflow: visible;
}

button.jp-Dialog-button:focus {
  outline: 1px solid var(--jp-brand-color1);
  outline-offset: 4px;
  -moz-outline-radius: 0;
}

button.jp-Dialog-button:focus::-moz-focus-inner {
  border: 0;
}

button.jp-Dialog-button.jp-mod-styled.jp-mod-accept:focus,
button.jp-Dialog-button.jp-mod-styled.jp-mod-warn:focus,
button.jp-Dialog-button.jp-mod-styled.jp-mod-reject:focus {
  outline-offset: 4px;
  -moz-outline-radius: 0;
}

button.jp-Dialog-button.jp-mod-styled.jp-mod-accept:focus {
  outline: 1px solid var(--jp-accept-color-normal, var(--jp-brand-color1));
}

button.jp-Dialog-button.jp-mod-styled.jp-mod-warn:focus {
  outline: 1px solid var(--jp-warn-color-normal, var(--jp-error-color1));
}

button.jp-Dialog-button.jp-mod-styled.jp-mod-reject:focus {
  outline: 1px solid var(--jp-reject-color-normal, var(--md-grey-600));
}

button.jp-Dialog-close-button {
  padding: 0;
  height: 100%;
  min-width: unset;
  min-height: unset;
}

.jp-Dialog-header {
  display: flex;
  justify-content: space-between;
  flex: 0 0 auto;
  padding-bottom: 12px;
  font-size: var(--jp-ui-font-size3);
  font-weight: 400;
  color: var(--jp-ui-font-color1);
}

.jp-Dialog-body {
  display: flex;
  flex-direction: column;
  flex: 1 1 auto;
  font-size: var(--jp-ui-font-size1);
  background: var(--jp-layout-color1);
  color: var(--jp-ui-font-color1);
  overflow: auto;
}

.jp-Dialog-footer {
  display: flex;
  flex-direction: row;
  justify-content: flex-end;
  align-items: center;
  flex: 0 0 auto;
  margin-left: -12px;
  margin-right: -12px;
  padding: 12px;
}

.jp-Dialog-checkbox {
  padding-right: 5px;
}

.jp-Dialog-checkbox > input:focus-visible {
  outline: 1px solid var(--jp-input-active-border-color);
  outline-offset: 1px;
}

.jp-Dialog-spacer {
  flex: 1 1 auto;
}

.jp-Dialog-title {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.jp-Dialog-body > .jp-select-wrapper {
  width: 100%;
}

.jp-Dialog-body > button {
  padding: 0 16px;
}

.jp-Dialog-body > label {
  line-height: 1.4;
  color: var(--jp-ui-font-color0);
}

.jp-Dialog-button.jp-mod-styled:not(:last-child) {
  margin-right: 12px;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

.jp-Input-Boolean-Dialog {
  flex-direction: row-reverse;
  align-items: end;
  width: 100%;
}

.jp-Input-Boolean-Dialog > label {
  flex: 1 1 auto;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2016, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-MainAreaWidget > :focus {
  outline: none;
}

.jp-MainAreaWidget .jp-MainAreaWidget-error {
  padding: 6px;
}

.jp-MainAreaWidget .jp-MainAreaWidget-error > pre {
  width: auto;
  padding: 10px;
  background: var(--jp-error-color3);
  border: var(--jp-border-width) solid var(--jp-error-color1);
  border-radius: var(--jp-border-radius);
  color: var(--jp-ui-font-color1);
  font-size: var(--jp-ui-font-size1);
  white-space: pre-wrap;
  word-wrap: break-word;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/**
 * google-material-color v1.2.6
 * https://github.com/danlevan/google-material-color
 */
:root {
  --md-red-50: #ffebee;
  --md-red-100: #ffcdd2;
  --md-red-200: #ef9a9a;
  --md-red-300: #e57373;
  --md-red-400: #ef5350;
  --md-red-500: #f44336;
  --md-red-600: #e53935;
  --md-red-700: #d32f2f;
  --md-red-800: #c62828;
  --md-red-900: #b71c1c;
  --md-red-A100: #ff8a80;
  --md-red-A200: #ff5252;
  --md-red-A400: #ff1744;
  --md-red-A700: #d50000;
  --md-pink-50: #fce4ec;
  --md-pink-100: #f8bbd0;
  --md-pink-200: #f48fb1;
  --md-pink-300: #f06292;
  --md-pink-400: #ec407a;
  --md-pink-500: #e91e63;
  --md-pink-600: #d81b60;
  --md-pink-700: #c2185b;
  --md-pink-800: #ad1457;
  --md-pink-900: #880e4f;
  --md-pink-A100: #ff80ab;
  --md-pink-A200: #ff4081;
  --md-pink-A400: #f50057;
  --md-pink-A700: #c51162;
  --md-purple-50: #f3e5f5;
  --md-purple-100: #e1bee7;
  --md-purple-200: #ce93d8;
  --md-purple-300: #ba68c8;
  --md-purple-400: #ab47bc;
  --md-purple-500: #9c27b0;
  --md-purple-600: #8e24aa;
  --md-purple-700: #7b1fa2;
  --md-purple-800: #6a1b9a;
  --md-purple-900: #4a148c;
  --md-purple-A100: #ea80fc;
  --md-purple-A200: #e040fb;
  --md-purple-A400: #d500f9;
  --md-purple-A700: #a0f;
  --md-deep-purple-50: #ede7f6;
  --md-deep-purple-100: #d1c4e9;
  --md-deep-purple-200: #b39ddb;
  --md-deep-purple-300: #9575cd;
  --md-deep-purple-400: #7e57c2;
  --md-deep-purple-500: #673ab7;
  --md-deep-purple-600: #5e35b1;
  --md-deep-purple-700: #512da8;
  --md-deep-purple-800: #4527a0;
  --md-deep-purple-900: #311b92;
  --md-deep-purple-A100: #b388ff;
  --md-deep-purple-A200: #7c4dff;
  --md-deep-purple-A400: #651fff;
  --md-deep-purple-A700: #6200ea;
  --md-indigo-50: #e8eaf6;
  --md-indigo-100: #c5cae9;
  --md-indigo-200: #9fa8da;
  --md-indigo-300: #7986cb;
  --md-indigo-400: #5c6bc0;
  --md-indigo-500: #3f51b5;
  --md-indigo-600: #3949ab;
  --md-indigo-700: #303f9f;
  --md-indigo-800: #283593;
  --md-indigo-900: #1a237e;
  --md-indigo-A100: #8c9eff;
  --md-indigo-A200: #536dfe;
  --md-indigo-A400: #3d5afe;
  --md-indigo-A700: #304ffe;
  --md-blue-50: #e3f2fd;
  --md-blue-100: #bbdefb;
  --md-blue-200: #90caf9;
  --md-blue-300: #64b5f6;
  --md-blue-400: #42a5f5;
  --md-blue-500: #2196f3;
  --md-blue-600: #1e88e5;
  --md-blue-700: #1976d2;
  --md-blue-800: #1565c0;
  --md-blue-900: #0d47a1;
  --md-blue-A100: #82b1ff;
  --md-blue-A200: #448aff;
  --md-blue-A400: #2979ff;
  --md-blue-A700: #2962ff;
  --md-light-blue-50: #e1f5fe;
  --md-light-blue-100: #b3e5fc;
  --md-light-blue-200: #81d4fa;
  --md-light-blue-300: #4fc3f7;
  --md-light-blue-400: #29b6f6;
  --md-light-blue-500: #03a9f4;
  --md-light-blue-600: #039be5;
  --md-light-blue-700: #0288d1;
  --md-light-blue-800: #0277bd;
  --md-light-blue-900: #01579b;
  --md-light-blue-A100: #80d8ff;
  --md-light-blue-A200: #40c4ff;
  --md-light-blue-A400: #00b0ff;
  --md-light-blue-A700: #0091ea;
  --md-cyan-50: #e0f7fa;
  --md-cyan-100: #b2ebf2;
  --md-cyan-200: #80deea;
  --md-cyan-300: #4dd0e1;
  --md-cyan-400: #26c6da;
  --md-cyan-500: #00bcd4;
  --md-cyan-600: #00acc1;
  --md-cyan-700: #0097a7;
  --md-cyan-800: #00838f;
  --md-cyan-900: #006064;
  --md-cyan-A100: #84ffff;
  --md-cyan-A200: #18ffff;
  --md-cyan-A400: #00e5ff;
  --md-cyan-A700: #00b8d4;
  --md-teal-50: #e0f2f1;
  --md-teal-100: #b2dfdb;
  --md-teal-200: #80cbc4;
  --md-teal-300: #4db6ac;
  --md-teal-400: #26a69a;
  --md-teal-500: #009688;
  --md-teal-600: #00897b;
  --md-teal-700: #00796b;
  --md-teal-800: #00695c;
  --md-teal-900: #004d40;
  --md-teal-A100: #a7ffeb;
  --md-teal-A200: #64ffda;
  --md-teal-A400: #1de9b6;
  --md-teal-A700: #00bfa5;
  --md-green-50: #e8f5e9;
  --md-green-100: #c8e6c9;
  --md-green-200: #a5d6a7;
  --md-green-300: #81c784;
  --md-green-400: #66bb6a;
  --md-green-500: #4caf50;
  --md-green-600: #43a047;
  --md-green-700: #388e3c;
  --md-green-800: #2e7d32;
  --md-green-900: #1b5e20;
  --md-green-A100: #b9f6ca;
  --md-green-A200: #69f0ae;
  --md-green-A400: #00e676;
  --md-green-A700: #00c853;
  --md-light-green-50: #f1f8e9;
  --md-light-green-100: #dcedc8;
  --md-light-green-200: #c5e1a5;
  --md-light-green-300: #aed581;
  --md-light-green-400: #9ccc65;
  --md-light-green-500: #8bc34a;
  --md-light-green-600: #7cb342;
  --md-light-green-700: #689f38;
  --md-light-green-800: #558b2f;
  --md-light-green-900: #33691e;
  --md-light-green-A100: #ccff90;
  --md-light-green-A200: #b2ff59;
  --md-light-green-A400: #76ff03;
  --md-light-green-A700: #64dd17;
  --md-lime-50: #f9fbe7;
  --md-lime-100: #f0f4c3;
  --md-lime-200: #e6ee9c;
  --md-lime-300: #dce775;
  --md-lime-400: #d4e157;
  --md-lime-500: #cddc39;
  --md-lime-600: #c0ca33;
  --md-lime-700: #afb42b;
  --md-lime-800: #9e9d24;
  --md-lime-900: #827717;
  --md-lime-A100: #f4ff81;
  --md-lime-A200: #eeff41;
  --md-lime-A400: #c6ff00;
  --md-lime-A700: #aeea00;
  --md-yellow-50: #fffde7;
  --md-yellow-100: #fff9c4;
  --md-yellow-200: #fff59d;
  --md-yellow-300: #fff176;
  --md-yellow-400: #ffee58;
  --md-yellow-500: #ffeb3b;
  --md-yellow-600: #fdd835;
  --md-yellow-700: #fbc02d;
  --md-yellow-800: #f9a825;
  --md-yellow-900: #f57f17;
  --md-yellow-A100: #ffff8d;
  --md-yellow-A200: #ff0;
  --md-yellow-A400: #ffea00;
  --md-yellow-A700: #ffd600;
  --md-amber-50: #fff8e1;
  --md-amber-100: #ffecb3;
  --md-amber-200: #ffe082;
  --md-amber-300: #ffd54f;
  --md-amber-400: #ffca28;
  --md-amber-500: #ffc107;
  --md-amber-600: #ffb300;
  --md-amber-700: #ffa000;
  --md-amber-800: #ff8f00;
  --md-amber-900: #ff6f00;
  --md-amber-A100: #ffe57f;
  --md-amber-A200: #ffd740;
  --md-amber-A400: #ffc400;
  --md-amber-A700: #ffab00;
  --md-orange-50: #fff3e0;
  --md-orange-100: #ffe0b2;
  --md-orange-200: #ffcc80;
  --md-orange-300: #ffb74d;
  --md-orange-400: #ffa726;
  --md-orange-500: #ff9800;
  --md-orange-600: #fb8c00;
  --md-orange-700: #f57c00;
  --md-orange-800: #ef6c00;
  --md-orange-900: #e65100;
  --md-orange-A100: #ffd180;
  --md-orange-A200: #ffab40;
  --md-orange-A400: #ff9100;
  --md-orange-A700: #ff6d00;
  --md-deep-orange-50: #fbe9e7;
  --md-deep-orange-100: #ffccbc;
  --md-deep-orange-200: #ffab91;
  --md-deep-orange-300: #ff8a65;
  --md-deep-orange-400: #ff7043;
  --md-deep-orange-500: #ff5722;
  --md-deep-orange-600: #f4511e;
  --md-deep-orange-700: #e64a19;
  --md-deep-orange-800: #d84315;
  --md-deep-orange-900: #bf360c;
  --md-deep-orange-A100: #ff9e80;
  --md-deep-orange-A200: #ff6e40;
  --md-deep-orange-A400: #ff3d00;
  --md-deep-orange-A700: #dd2c00;
  --md-brown-50: #efebe9;
  --md-brown-100: #d7ccc8;
  --md-brown-200: #bcaaa4;
  --md-brown-300: #a1887f;
  --md-brown-400: #8d6e63;
  --md-brown-500: #795548;
  --md-brown-600: #6d4c41;
  --md-brown-700: #5d4037;
  --md-brown-800: #4e342e;
  --md-brown-900: #3e2723;
  --md-grey-50: #fafafa;
  --md-grey-100: #f5f5f5;
  --md-grey-200: #eee;
  --md-grey-300: #e0e0e0;
  --md-grey-400: #bdbdbd;
  --md-grey-500: #9e9e9e;
  --md-grey-600: #757575;
  --md-grey-700: #616161;
  --md-grey-800: #424242;
  --md-grey-900: #212121;
  --md-blue-grey-50: #eceff1;
  --md-blue-grey-100: #cfd8dc;
  --md-blue-grey-200: #b0bec5;
  --md-blue-grey-300: #90a4ae;
  --md-blue-grey-400: #78909c;
  --md-blue-grey-500: #607d8b;
  --md-blue-grey-600: #546e7a;
  --md-blue-grey-700: #455a64;
  --md-blue-grey-800: #37474f;
  --md-blue-grey-900: #263238;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2017, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| RenderedText
|----------------------------------------------------------------------------*/

:root {
  /* This is the padding value to fill the gaps between lines containing spans with background color. */
  --jp-private-code-span-padding: calc(
    (var(--jp-code-line-height) - 1) * var(--jp-code-font-size) / 2
  );
}

.jp-RenderedText {
  text-align: left;
  padding-left: var(--jp-code-padding);
  line-height: var(--jp-code-line-height);
  font-family: var(--jp-code-font-family);
}

.jp-RenderedText pre,
.jp-RenderedJavaScript pre,
.jp-RenderedHTMLCommon pre {
  color: var(--jp-content-font-color1);
  font-size: var(--jp-code-font-size);
  border: none;
  margin: 0;
  padding: 0;
}

.jp-RenderedText pre a:link {
  text-decoration: none;
  color: var(--jp-content-link-color);
}

.jp-RenderedText pre a:hover {
  text-decoration: underline;
  color: var(--jp-content-link-color);
}

.jp-RenderedText pre a:visited {
  text-decoration: none;
  color: var(--jp-content-link-color);
}

/* console foregrounds and backgrounds */
.jp-RenderedText pre .ansi-black-fg {
  color: #3e424d;
}

.jp-RenderedText pre .ansi-red-fg {
  color: #e75c58;
}

.jp-RenderedText pre .ansi-green-fg {
  color: #00a250;
}

.jp-RenderedText pre .ansi-yellow-fg {
  color: #ddb62b;
}

.jp-RenderedText pre .ansi-blue-fg {
  color: #208ffb;
}

.jp-RenderedText pre .ansi-magenta-fg {
  color: #d160c4;
}

.jp-RenderedText pre .ansi-cyan-fg {
  color: #60c6c8;
}

.jp-RenderedText pre .ansi-white-fg {
  color: #c5c1b4;
}

.jp-RenderedText pre .ansi-black-bg {
  background-color: #3e424d;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-red-bg {
  background-color: #e75c58;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-green-bg {
  background-color: #00a250;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-yellow-bg {
  background-color: #ddb62b;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-blue-bg {
  background-color: #208ffb;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-magenta-bg {
  background-color: #d160c4;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-cyan-bg {
  background-color: #60c6c8;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-white-bg {
  background-color: #c5c1b4;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-black-intense-fg {
  color: #282c36;
}

.jp-RenderedText pre .ansi-red-intense-fg {
  color: #b22b31;
}

.jp-RenderedText pre .ansi-green-intense-fg {
  color: #007427;
}

.jp-RenderedText pre .ansi-yellow-intense-fg {
  color: #b27d12;
}

.jp-RenderedText pre .ansi-blue-intense-fg {
  color: #0065ca;
}

.jp-RenderedText pre .ansi-magenta-intense-fg {
  color: #a03196;
}

.jp-RenderedText pre .ansi-cyan-intense-fg {
  color: #258f8f;
}

.jp-RenderedText pre .ansi-white-intense-fg {
  color: #a1a6b2;
}

.jp-RenderedText pre .ansi-black-intense-bg {
  background-color: #282c36;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-red-intense-bg {
  background-color: #b22b31;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-green-intense-bg {
  background-color: #007427;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-yellow-intense-bg {
  background-color: #b27d12;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-blue-intense-bg {
  background-color: #0065ca;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-magenta-intense-bg {
  background-color: #a03196;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-cyan-intense-bg {
  background-color: #258f8f;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-white-intense-bg {
  background-color: #a1a6b2;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-default-inverse-fg {
  color: var(--jp-ui-inverse-font-color0);
}

.jp-RenderedText pre .ansi-default-inverse-bg {
  background-color: var(--jp-inverse-layout-color0);
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-bold {
  font-weight: bold;
}

.jp-RenderedText pre .ansi-underline {
  text-decoration: underline;
}

.jp-RenderedText[data-mime-type='application/vnd.jupyter.stderr'] {
  background: var(--jp-rendermime-error-background);
  padding-top: var(--jp-code-padding);
}

/*-----------------------------------------------------------------------------
| RenderedLatex
|----------------------------------------------------------------------------*/

.jp-RenderedLatex {
  color: var(--jp-content-font-color1);
  font-size: var(--jp-content-font-size1);
  line-height: var(--jp-content-line-height);
}

/* Left-justify outputs.*/
.jp-OutputArea-output.jp-RenderedLatex {
  padding: var(--jp-code-padding);
  text-align: left;
}

/*-----------------------------------------------------------------------------
| RenderedHTML
|----------------------------------------------------------------------------*/

.jp-RenderedHTMLCommon {
  color: var(--jp-content-font-color1);
  font-family: var(--jp-content-font-family);
  font-size: var(--jp-content-font-size1);
  line-height: var(--jp-content-line-height);

  /* Give a bit more R padding on Markdown text to keep line lengths reasonable */
  padding-right: 20px;
}

.jp-RenderedHTMLCommon em {
  font-style: italic;
}

.jp-RenderedHTMLCommon strong {
  font-weight: bold;
}

.jp-RenderedHTMLCommon u {
  text-decoration: underline;
}

.jp-RenderedHTMLCommon a:link {
  text-decoration: none;
  color: var(--jp-content-link-color);
}

.jp-RenderedHTMLCommon a:hover {
  text-decoration: underline;
  color: var(--jp-content-link-color);
}

.jp-RenderedHTMLCommon a:visited {
  text-decoration: none;
  color: var(--jp-content-link-color);
}

/* Headings */

.jp-RenderedHTMLCommon h1,
.jp-RenderedHTMLCommon h2,
.jp-RenderedHTMLCommon h3,
.jp-RenderedHTMLCommon h4,
.jp-RenderedHTMLCommon h5,
.jp-RenderedHTMLCommon h6 {
  line-height: var(--jp-content-heading-line-height);
  font-weight: var(--jp-content-heading-font-weight);
  font-style: normal;
  margin: var(--jp-content-heading-margin-top) 0
    var(--jp-content-heading-margin-bottom) 0;
}

.jp-RenderedHTMLCommon h1:first-child,
.jp-RenderedHTMLCommon h2:first-child,
.jp-RenderedHTMLCommon h3:first-child,
.jp-RenderedHTMLCommon h4:first-child,
.jp-RenderedHTMLCommon h5:first-child,
.jp-RenderedHTMLCommon h6:first-child {
  margin-top: calc(0.5 * var(--jp-content-heading-margin-top));
}

.jp-RenderedHTMLCommon h1:last-child,
.jp-RenderedHTMLCommon h2:last-child,
.jp-RenderedHTMLCommon h3:last-child,
.jp-RenderedHTMLCommon h4:last-child,
.jp-RenderedHTMLCommon h5:last-child,
.jp-RenderedHTMLCommon h6:last-child {
  margin-bottom: calc(0.5 * var(--jp-content-heading-margin-bottom));
}

.jp-RenderedHTMLCommon h1 {
  font-size: var(--jp-content-font-size5);
}

.jp-RenderedHTMLCommon h2 {
  font-size: var(--jp-content-font-size4);
}

.jp-RenderedHTMLCommon h3 {
  font-size: var(--jp-content-font-size3);
}

.jp-RenderedHTMLCommon h4 {
  font-size: var(--jp-content-font-size2);
}

.jp-RenderedHTMLCommon h5 {
  font-size: var(--jp-content-font-size1);
}

.jp-RenderedHTMLCommon h6 {
  font-size: var(--jp-content-font-size0);
}

/* Lists */

/* stylelint-disable selector-max-type, selector-max-compound-selectors */

.jp-RenderedHTMLCommon ul:not(.list-inline),
.jp-RenderedHTMLCommon ol:not(.list-inline) {
  padding-left: 2em;
}

.jp-RenderedHTMLCommon ul {
  list-style: disc;
}

.jp-RenderedHTMLCommon ul ul {
  list-style: square;
}

.jp-RenderedHTMLCommon ul ul ul {
  list-style: circle;
}

.jp-RenderedHTMLCommon ol {
  list-style: decimal;
}

.jp-RenderedHTMLCommon ol ol {
  list-style: upper-alpha;
}

.jp-RenderedHTMLCommon ol ol ol {
  list-style: lower-alpha;
}

.jp-RenderedHTMLCommon ol ol ol ol {
  list-style: lower-roman;
}

.jp-RenderedHTMLCommon ol ol ol ol ol {
  list-style: decimal;
}

.jp-RenderedHTMLCommon ol,
.jp-RenderedHTMLCommon ul {
  margin-bottom: 1em;
}

.jp-RenderedHTMLCommon ul ul,
.jp-RenderedHTMLCommon ul ol,
.jp-RenderedHTMLCommon ol ul,
.jp-RenderedHTMLCommon ol ol {
  margin-bottom: 0;
}

/* stylelint-enable selector-max-type, selector-max-compound-selectors */

.jp-RenderedHTMLCommon hr {
  color: var(--jp-border-color2);
  background-color: var(--jp-border-color1);
  margin-top: 1em;
  margin-bottom: 1em;
}

.jp-RenderedHTMLCommon > pre {
  margin: 1.5em 2em;
}

.jp-RenderedHTMLCommon pre,
.jp-RenderedHTMLCommon code {
  border: 0;
  background-color: var(--jp-layout-color0);
  color: var(--jp-content-font-color1);
  font-family: var(--jp-code-font-family);
  font-size: inherit;
  line-height: var(--jp-code-line-height);
  padding: 0;
  white-space: pre-wrap;
}

.jp-RenderedHTMLCommon :not(pre) > code {
  background-color: var(--jp-layout-color2);
  padding: 1px 5px;
}

/* Tables */

.jp-RenderedHTMLCommon table {
  border-collapse: collapse;
  border-spacing: 0;
  border: none;
  color: var(--jp-ui-font-color1);
  font-size: var(--jp-ui-font-size1);
  table-layout: fixed;
  margin-left: auto;
  margin-bottom: 1em;
  margin-right: auto;
}

.jp-RenderedHTMLCommon thead {
  border-bottom: var(--jp-border-width) solid var(--jp-border-color1);
  vertical-align: bottom;
}

.jp-RenderedHTMLCommon td,
.jp-RenderedHTMLCommon th,
.jp-RenderedHTMLCommon tr {
  vertical-align: middle;
  padding: 0.5em;
  line-height: normal;
  white-space: normal;
  max-width: none;
  border: none;
}

.jp-RenderedMarkdown.jp-RenderedHTMLCommon td,
.jp-RenderedMarkdown.jp-RenderedHTMLCommon th {
  max-width: none;
}

:not(.jp-RenderedMarkdown).jp-RenderedHTMLCommon td,
:not(.jp-RenderedMarkdown).jp-RenderedHTMLCommon th,
:not(.jp-RenderedMarkdown).jp-RenderedHTMLCommon tr {
  text-align: right;
}

.jp-RenderedHTMLCommon th {
  font-weight: bold;
}

.jp-RenderedHTMLCommon tbody tr:nth-child(odd) {
  background: var(--jp-layout-color0);
}

.jp-RenderedHTMLCommon tbody tr:nth-child(even) {
  background: var(--jp-rendermime-table-row-background);
}

.jp-RenderedHTMLCommon tbody tr:hover {
  background: var(--jp-rendermime-table-row-hover-background);
}

.jp-RenderedHTMLCommon p {
  text-align: left;
  margin: 0;
  margin-bottom: 1em;
}

.jp-RenderedHTMLCommon img {
  -moz-force-broken-image-icon: 1;
}

/* Restrict to direct children as other images could be nested in other content. */
.jp-RenderedHTMLCommon > img {
  display: block;
  margin-left: 0;
  margin-right: 0;
  margin-bottom: 1em;
}

/* Change color behind transparent images if they need it... */
[data-jp-theme-light='false'] .jp-RenderedImage img.jp-needs-light-background {
  background-color: var(--jp-inverse-layout-color1);
}

[data-jp-theme-light='true'] .jp-RenderedImage img.jp-needs-dark-background {
  background-color: var(--jp-inverse-layout-color1);
}

.jp-RenderedHTMLCommon img,
.jp-RenderedImage img,
.jp-RenderedHTMLCommon svg,
.jp-RenderedSVG svg {
  max-width: 100%;
  height: auto;
}

.jp-RenderedHTMLCommon img.jp-mod-unconfined,
.jp-RenderedImage img.jp-mod-unconfined,
.jp-RenderedHTMLCommon svg.jp-mod-unconfined,
.jp-RenderedSVG svg.jp-mod-unconfined {
  max-width: none;
}

.jp-RenderedHTMLCommon .alert {
  padding: var(--jp-notebook-padding);
  border: var(--jp-border-width) solid transparent;
  border-radius: var(--jp-border-radius);
  margin-bottom: 1em;
}

.jp-RenderedHTMLCommon .alert-info {
  color: var(--jp-info-color0);
  background-color: var(--jp-info-color3);
  border-color: var(--jp-info-color2);
}

.jp-RenderedHTMLCommon .alert-info hr {
  border-color: var(--jp-info-color3);
}

.jp-RenderedHTMLCommon .alert-info > p:last-child,
.jp-RenderedHTMLCommon .alert-info > ul:last-child {
  margin-bottom: 0;
}

.jp-RenderedHTMLCommon .alert-warning {
  color: var(--jp-warn-color0);
  background-color: var(--jp-warn-color3);
  border-color: var(--jp-warn-color2);
}

.jp-RenderedHTMLCommon .alert-warning hr {
  border-color: var(--jp-warn-color3);
}

.jp-RenderedHTMLCommon .alert-warning > p:last-child,
.jp-RenderedHTMLCommon .alert-warning > ul:last-child {
  margin-bottom: 0;
}

.jp-RenderedHTMLCommon .alert-success {
  color: var(--jp-success-color0);
  background-color: var(--jp-success-color3);
  border-color: var(--jp-success-color2);
}

.jp-RenderedHTMLCommon .alert-success hr {
  border-color: var(--jp-success-color3);
}

.jp-RenderedHTMLCommon .alert-success > p:last-child,
.jp-RenderedHTMLCommon .alert-success > ul:last-child {
  margin-bottom: 0;
}

.jp-RenderedHTMLCommon .alert-danger {
  color: var(--jp-error-color0);
  background-color: var(--jp-error-color3);
  border-color: var(--jp-error-color2);
}

.jp-RenderedHTMLCommon .alert-danger hr {
  border-color: var(--jp-error-color3);
}

.jp-RenderedHTMLCommon .alert-danger > p:last-child,
.jp-RenderedHTMLCommon .alert-danger > ul:last-child {
  margin-bottom: 0;
}

.jp-RenderedHTMLCommon blockquote {
  margin: 1em 2em;
  padding: 0 1em;
  border-left: 5px solid var(--jp-border-color2);
}

a.jp-InternalAnchorLink {
  visibility: hidden;
  margin-left: 8px;
  color: var(--md-blue-800);
}

h1:hover .jp-InternalAnchorLink,
h2:hover .jp-InternalAnchorLink,
h3:hover .jp-InternalAnchorLink,
h4:hover .jp-InternalAnchorLink,
h5:hover .jp-InternalAnchorLink,
h6:hover .jp-InternalAnchorLink {
  visibility: visible;
}

.jp-RenderedHTMLCommon kbd {
  background-color: var(--jp-rendermime-table-row-background);
  border: 1px solid var(--jp-border-color0);
  border-bottom-color: var(--jp-border-color2);
  border-radius: 3px;
  box-shadow: inset 0 -1px 0 rgba(0, 0, 0, 0.25);
  display: inline-block;
  font-size: var(--jp-ui-font-size0);
  line-height: 1em;
  padding: 0.2em 0.5em;
}

/* Most direct children of .jp-RenderedHTMLCommon have a margin-bottom of 1.0.
 * At the bottom of cells this is a bit too much as there is also spacing
 * between cells. Going all the way to 0 gets too tight between markdown and
 * code cells.
 */
.jp-RenderedHTMLCommon > *:last-child {
  margin-bottom: 0.5em;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

.lm-cursor-backdrop {
  position: fixed;
  width: 200px;
  height: 200px;
  margin-top: -100px;
  margin-left: -100px;
  will-change: transform;
  z-index: 100;
}

.lm-mod-drag-image {
  will-change: transform;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

.jp-lineFormSearch {
  padding: 4px 12px;
  background-color: var(--jp-layout-color2);
  box-shadow: var(--jp-toolbar-box-shadow);
  z-index: 2;
  font-size: var(--jp-ui-font-size1);
}

.jp-lineFormCaption {
  font-size: var(--jp-ui-font-size0);
  line-height: var(--jp-ui-font-size1);
  margin-top: 4px;
  color: var(--jp-ui-font-color0);
}

.jp-baseLineForm {
  border: none;
  border-radius: 0;
  position: absolute;
  background-size: 16px;
  background-repeat: no-repeat;
  background-position: center;
  outline: none;
}

.jp-lineFormButtonContainer {
  top: 4px;
  right: 8px;
  height: 24px;
  padding: 0 12px;
  width: 12px;
}

.jp-lineFormButtonIcon {
  top: 0;
  right: 0;
  background-color: var(--jp-brand-color1);
  height: 100%;
  width: 100%;
  box-sizing: border-box;
  padding: 4px 6px;
}

.jp-lineFormButton {
  top: 0;
  right: 0;
  background-color: transparent;
  height: 100%;
  width: 100%;
  box-sizing: border-box;
}

.jp-lineFormWrapper {
  overflow: hidden;
  padding: 0 8px;
  border: 1px solid var(--jp-border-color0);
  background-color: var(--jp-input-active-background);
  height: 22px;
}

.jp-lineFormWrapperFocusWithin {
  border: var(--jp-border-width) solid var(--md-blue-500);
  box-shadow: inset 0 0 4px var(--md-blue-300);
}

.jp-lineFormInput {
  background: transparent;
  width: 200px;
  height: 100%;
  border: none;
  outline: none;
  color: var(--jp-ui-font-color0);
  line-height: 28px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2016, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-JSONEditor {
  display: flex;
  flex-direction: column;
  width: 100%;
}

.jp-JSONEditor-host {
  flex: 1 1 auto;
  border: var(--jp-border-width) solid var(--jp-input-border-color);
  border-radius: 0;
  background: var(--jp-layout-color0);
  min-height: 50px;
  padding: 1px;
}

.jp-JSONEditor.jp-mod-error .jp-JSONEditor-host {
  border-color: red;
  outline-color: red;
}

.jp-JSONEditor-header {
  display: flex;
  flex: 1 0 auto;
  padding: 0 0 0 12px;
}

.jp-JSONEditor-header label {
  flex: 0 0 auto;
}

.jp-JSONEditor-commitButton {
  height: 16px;
  width: 16px;
  background-size: 18px;
  background-repeat: no-repeat;
  background-position: center;
}

.jp-JSONEditor-host.jp-mod-focused {
  background-color: var(--jp-input-active-background);
  border: 1px solid var(--jp-input-active-border-color);
  box-shadow: var(--jp-input-box-shadow);
}

.jp-Editor.jp-mod-dropTarget {
  border: var(--jp-border-width) solid var(--jp-input-active-border-color);
  box-shadow: var(--jp-input-box-shadow);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/
.jp-DocumentSearch-input {
  border: none;
  outline: none;
  color: var(--jp-ui-font-color0);
  font-size: var(--jp-ui-font-size1);
  background-color: var(--jp-layout-color0);
  font-family: var(--jp-ui-font-family);
  padding: 2px 1px;
  resize: none;
}

.jp-DocumentSearch-overlay {
  position: absolute;
  background-color: var(--jp-toolbar-background);
  border-bottom: var(--jp-border-width) solid var(--jp-toolbar-border-color);
  border-left: var(--jp-border-width) solid var(--jp-toolbar-border-color);
  top: 0;
  right: 0;
  z-index: 7;
  min-width: 405px;
  padding: 2px;
  font-size: var(--jp-ui-font-size1);

  --jp-private-document-search-button-height: 20px;
}

.jp-DocumentSearch-overlay button {
  background-color: var(--jp-toolbar-background);
  outline: 0;
}

.jp-DocumentSearch-overlay button:hover {
  background-color: var(--jp-layout-color2);
}

.jp-DocumentSearch-overlay button:active {
  background-color: var(--jp-layout-color3);
}

.jp-DocumentSearch-overlay-row {
  display: flex;
  align-items: center;
  margin-bottom: 2px;
}

.jp-DocumentSearch-button-content {
  display: inline-block;
  cursor: pointer;
  box-sizing: border-box;
  width: 100%;
  height: 100%;
}

.jp-DocumentSearch-button-content svg {
  width: 100%;
  height: 100%;
}

.jp-DocumentSearch-input-wrapper {
  border: var(--jp-border-width) solid var(--jp-border-color0);
  display: flex;
  background-color: var(--jp-layout-color0);
  margin: 2px;
}

.jp-DocumentSearch-input-wrapper:focus-within {
  border-color: var(--jp-cell-editor-active-border-color);
}

.jp-DocumentSearch-toggle-wrapper,
.jp-DocumentSearch-button-wrapper {
  all: initial;
  overflow: hidden;
  display: inline-block;
  border: none;
  box-sizing: border-box;
}

.jp-DocumentSearch-toggle-wrapper {
  width: 14px;
  height: 14px;
}

.jp-DocumentSearch-button-wrapper {
  width: var(--jp-private-document-search-button-height);
  height: var(--jp-private-document-search-button-height);
}

.jp-DocumentSearch-toggle-wrapper:focus,
.jp-DocumentSearch-button-wrapper:focus {
  outline: var(--jp-border-width) solid
    var(--jp-cell-editor-active-border-color);
  outline-offset: -1px;
}

.jp-DocumentSearch-toggle-wrapper,
.jp-DocumentSearch-button-wrapper,
.jp-DocumentSearch-button-content:focus {
  outline: none;
}

.jp-DocumentSearch-toggle-placeholder {
  width: 5px;
}

.jp-DocumentSearch-input-button::before {
  display: block;
  padding-top: 100%;
}

.jp-DocumentSearch-input-button-off {
  opacity: var(--jp-search-toggle-off-opacity);
}

.jp-DocumentSearch-input-button-off:hover {
  opacity: var(--jp-search-toggle-hover-opacity);
}

.jp-DocumentSearch-input-button-on {
  opacity: var(--jp-search-toggle-on-opacity);
}

.jp-DocumentSearch-index-counter {
  padding-left: 10px;
  padding-right: 10px;
  user-select: none;
  min-width: 35px;
  display: inline-block;
}

.jp-DocumentSearch-up-down-wrapper {
  display: inline-block;
  padding-right: 2px;
  margin-left: auto;
  white-space: nowrap;
}

.jp-DocumentSearch-spacer {
  margin-left: auto;
}

.jp-DocumentSearch-up-down-wrapper button {
  outline: 0;
  border: none;
  width: var(--jp-private-document-search-button-height);
  height: var(--jp-private-document-search-button-height);
  vertical-align: middle;
  margin: 1px 5px 2px;
}

.jp-DocumentSearch-up-down-button:hover {
  background-color: var(--jp-layout-color2);
}

.jp-DocumentSearch-up-down-button:active {
  background-color: var(--jp-layout-color3);
}

.jp-DocumentSearch-filter-button {
  border-radius: var(--jp-border-radius);
}

.jp-DocumentSearch-filter-button:hover {
  background-color: var(--jp-layout-color2);
}

.jp-DocumentSearch-filter-button-enabled {
  background-color: var(--jp-layout-color2);
}

.jp-DocumentSearch-filter-button-enabled:hover {
  background-color: var(--jp-layout-color3);
}

.jp-DocumentSearch-search-options {
  padding: 0 8px;
  margin-left: 3px;
  width: 100%;
  display: grid;
  justify-content: start;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  justify-items: stretch;
}

.jp-DocumentSearch-search-filter-disabled {
  color: var(--jp-ui-font-color2);
}

.jp-DocumentSearch-search-filter {
  display: flex;
  align-items: center;
  user-select: none;
}

.jp-DocumentSearch-regex-error {
  color: var(--jp-error-color0);
}

.jp-DocumentSearch-replace-button-wrapper {
  overflow: hidden;
  display: inline-block;
  box-sizing: border-box;
  border: var(--jp-border-width) solid var(--jp-border-color0);
  margin: auto 2px;
  padding: 1px 4px;
  height: calc(var(--jp-private-document-search-button-height) + 2px);
}

.jp-DocumentSearch-replace-button-wrapper:focus {
  border: var(--jp-border-width) solid var(--jp-cell-editor-active-border-color);
}

.jp-DocumentSearch-replace-button {
  display: inline-block;
  text-align: center;
  cursor: pointer;
  box-sizing: border-box;
  color: var(--jp-ui-font-color1);

  /* height - 2 * (padding of wrapper) */
  line-height: calc(var(--jp-private-document-search-button-height) - 2px);
  width: 100%;
  height: 100%;
}

.jp-DocumentSearch-replace-button:focus {
  outline: none;
}

.jp-DocumentSearch-replace-wrapper-class {
  margin-left: 14px;
  display: flex;
}

.jp-DocumentSearch-replace-toggle {
  border: none;
  background-color: var(--jp-toolbar-background);
  border-radius: var(--jp-border-radius);
}

.jp-DocumentSearch-replace-toggle:hover {
  background-color: var(--jp-layout-color2);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.cm-editor {
  line-height: var(--jp-code-line-height);
  font-size: var(--jp-code-font-size);
  font-family: var(--jp-code-font-family);
  border: 0;
  border-radius: 0;
  height: auto;

  /* Changed to auto to autogrow */
}

.cm-editor pre {
  padding: 0 var(--jp-code-padding);
}

.jp-CodeMirrorEditor[data-type='inline'] .cm-dialog {
  background-color: var(--jp-layout-color0);
  color: var(--jp-content-font-color1);
}

.jp-CodeMirrorEditor {
  cursor: text;
}

/* When zoomed out 67% and 33% on a screen of 1440 width x 900 height */
@media screen and (min-width: 2138px) and (max-width: 4319px) {
  .jp-CodeMirrorEditor[data-type='inline'] .cm-cursor {
    border-left: var(--jp-code-cursor-width1) solid
      var(--jp-editor-cursor-color);
  }
}

/* When zoomed out less than 33% */
@media screen and (min-width: 4320px) {
  .jp-CodeMirrorEditor[data-type='inline'] .cm-cursor {
    border-left: var(--jp-code-cursor-width2) solid
      var(--jp-editor-cursor-color);
  }
}

.cm-editor.jp-mod-readOnly .cm-cursor {
  display: none;
}

.jp-CollaboratorCursor {
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-top: none;
  border-bottom: 3px solid;
  background-clip: content-box;
  margin-left: -5px;
  margin-right: -5px;
}

.cm-searching,
.cm-searching span {
  /* `.cm-searching span`: we need to override syntax highlighting */
  background-color: var(--jp-search-unselected-match-background-color);
  color: var(--jp-search-unselected-match-color);
}

.cm-searching::selection,
.cm-searching span::selection {
  background-color: var(--jp-search-unselected-match-background-color);
  color: var(--jp-search-unselected-match-color);
}

.jp-current-match > .cm-searching,
.jp-current-match > .cm-searching span,
.cm-searching > .jp-current-match,
.cm-searching > .jp-current-match span {
  background-color: var(--jp-search-selected-match-background-color);
  color: var(--jp-search-selected-match-color);
}

.jp-current-match > .cm-searching::selection,
.cm-searching > .jp-current-match::selection,
.jp-current-match > .cm-searching span::selection {
  background-color: var(--jp-search-selected-match-background-color);
  color: var(--jp-search-selected-match-color);
}

.cm-trailingspace {
  background-image: url(data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAgAAAAFCAYAAAB4ka1VAAAAsElEQVQIHQGlAFr/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA7+r3zKmT0/+pk9P/7+r3zAAAAAAAAAAABAAAAAAAAAAA6OPzM+/q9wAAAAAA6OPzMwAAAAAAAAAAAgAAAAAAAAAAGR8NiRQaCgAZIA0AGR8NiQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQyoYJ/SY80UAAAAASUVORK5CYII=);
  background-position: center left;
  background-repeat: repeat-x;
}

.jp-CollaboratorCursor-hover {
  position: absolute;
  z-index: 1;
  transform: translateX(-50%);
  color: white;
  border-radius: 3px;
  padding-left: 4px;
  padding-right: 4px;
  padding-top: 1px;
  padding-bottom: 1px;
  text-align: center;
  font-size: var(--jp-ui-font-size1);
  white-space: nowrap;
}

.jp-CodeMirror-ruler {
  border-left: 1px dashed var(--jp-border-color2);
}

/* Styles for shared cursors (remote cursor locations and selected ranges) */
.jp-CodeMirrorEditor .cm-ySelectionCaret {
  position: relative;
  border-left: 1px solid black;
  margin-left: -1px;
  margin-right: -1px;
  box-sizing: border-box;
}

.jp-CodeMirrorEditor .cm-ySelectionCaret > .cm-ySelectionInfo {
  white-space: nowrap;
  position: absolute;
  top: -1.15em;
  padding-bottom: 0.05em;
  left: -1px;
  font-size: 0.95em;
  font-family: var(--jp-ui-font-family);
  font-weight: bold;
  line-height: normal;
  user-select: none;
  color: white;
  padding-left: 2px;
  padding-right: 2px;
  z-index: 101;
  transition: opacity 0.3s ease-in-out;
}

.jp-CodeMirrorEditor .cm-ySelectionInfo {
  transition-delay: 0.7s;
  opacity: 0;
}

.jp-CodeMirrorEditor .cm-ySelectionCaret:hover > .cm-ySelectionInfo {
  opacity: 1;
  transition-delay: 0s;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-MimeDocument {
  outline: none;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Variables
|----------------------------------------------------------------------------*/

:root {
  --jp-private-filebrowser-button-height: 28px;
  --jp-private-filebrowser-button-width: 48px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-FileBrowser .jp-SidePanel-content {
  display: flex;
  flex-direction: column;
}

.jp-FileBrowser-toolbar.jp-Toolbar {
  flex-wrap: wrap;
  row-gap: 12px;
  border-bottom: none;
  height: auto;
  margin: 8px 12px 0;
  box-shadow: none;
  padding: 0;
  justify-content: flex-start;
}

.jp-FileBrowser-Panel {
  flex: 1 1 auto;
  display: flex;
  flex-direction: column;
}

.jp-BreadCrumbs {
  flex: 0 0 auto;
  margin: 8px 12px;
}

.jp-BreadCrumbs-item {
  margin: 0 2px;
  padding: 0 2px;
  border-radius: var(--jp-border-radius);
  cursor: pointer;
}

.jp-BreadCrumbs-item:hover {
  background-color: var(--jp-layout-color2);
}

.jp-BreadCrumbs-item:first-child {
  margin-left: 0;
}

.jp-BreadCrumbs-item.jp-mod-dropTarget {
  background-color: var(--jp-brand-color2);
  opacity: 0.7;
}

/*-----------------------------------------------------------------------------
| Buttons
|----------------------------------------------------------------------------*/

.jp-FileBrowser-toolbar > .jp-Toolbar-item {
  flex: 0 0 auto;
  padding-left: 0;
  padding-right: 2px;
  align-items: center;
  height: unset;
}

.jp-FileBrowser-toolbar > .jp-Toolbar-item .jp-ToolbarButtonComponent {
  width: 40px;
}

/*-----------------------------------------------------------------------------
| Other styles
|----------------------------------------------------------------------------*/

.jp-FileDialog.jp-mod-conflict input {
  color: var(--jp-error-color1);
}

.jp-FileDialog .jp-new-name-title {
  margin-top: 12px;
}

.jp-LastModified-hidden {
  display: none;
}

.jp-FileSize-hidden {
  display: none;
}

.jp-FileBrowser .lm-AccordionPanel > h3:first-child {
  display: none;
}

/*-----------------------------------------------------------------------------
| DirListing
|----------------------------------------------------------------------------*/

.jp-DirListing {
  flex: 1 1 auto;
  display: flex;
  flex-direction: column;
  outline: 0;
}

.jp-DirListing-header {
  flex: 0 0 auto;
  display: flex;
  flex-direction: row;
  align-items: center;
  overflow: hidden;
  border-top: var(--jp-border-width) solid var(--jp-border-color2);
  border-bottom: var(--jp-border-width) solid var(--jp-border-color1);
  box-shadow: var(--jp-toolbar-box-shadow);
  z-index: 2;
}

.jp-DirListing-headerItem {
  padding: 4px 12px 2px;
  font-weight: 500;
}

.jp-DirListing-headerItem:hover {
  background: var(--jp-layout-color2);
}

.jp-DirListing-headerItem.jp-id-name {
  flex: 1 0 84px;
}

.jp-DirListing-headerItem.jp-id-modified {
  flex: 0 0 112px;
  border-left: var(--jp-border-width) solid var(--jp-border-color2);
  text-align: right;
}

.jp-DirListing-headerItem.jp-id-filesize {
  flex: 0 0 75px;
  border-left: var(--jp-border-width) solid var(--jp-border-color2);
  text-align: right;
}

.jp-id-narrow {
  display: none;
  flex: 0 0 5px;
  padding: 4px;
  border-left: var(--jp-border-width) solid var(--jp-border-color2);
  text-align: right;
  color: var(--jp-border-color2);
}

.jp-DirListing-narrow .jp-id-narrow {
  display: block;
}

.jp-DirListing-narrow .jp-id-modified,
.jp-DirListing-narrow .jp-DirListing-itemModified {
  display: none;
}

.jp-DirListing-headerItem.jp-mod-selected {
  font-weight: 600;
}

/* increase specificity to override bundled default */
.jp-DirListing-content {
  flex: 1 1 auto;
  margin: 0;
  padding: 0;
  list-style-type: none;
  overflow: auto;
  background-color: var(--jp-layout-color1);
}

.jp-DirListing-content mark {
  color: var(--jp-ui-font-color0);
  background-color: transparent;
  font-weight: bold;
}

.jp-DirListing-content .jp-DirListing-item.jp-mod-selected mark {
  color: var(--jp-ui-inverse-font-color0);
}

/* Style the directory listing content when a user drops a file to upload */
.jp-DirListing.jp-mod-native-drop .jp-DirListing-content {
  outline: 5px dashed rgba(128, 128, 128, 0.5);
  outline-offset: -10px;
  cursor: copy;
}

.jp-DirListing-item {
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 4px 12px;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

.jp-DirListing-checkboxWrapper {
  /* Increases hit area of checkbox. */
  padding: 4px;
}

.jp-DirListing-header
  .jp-DirListing-checkboxWrapper
  + .jp-DirListing-headerItem {
  padding-left: 4px;
}

.jp-DirListing-content .jp-DirListing-checkboxWrapper {
  position: relative;
  left: -4px;
  margin: -4px 0 -4px -8px;
}

.jp-DirListing-checkboxWrapper.jp-mod-visible {
  visibility: visible;
}

/* For devices that support hovering, hide checkboxes until hovered, selected...
*/
@media (hover: hover) {
  .jp-DirListing-checkboxWrapper {
    visibility: hidden;
  }

  .jp-DirListing-item:hover .jp-DirListing-checkboxWrapper,
  .jp-DirListing-item.jp-mod-selected .jp-DirListing-checkboxWrapper {
    visibility: visible;
  }
}

.jp-DirListing-item[data-is-dot] {
  opacity: 75%;
}

.jp-DirListing-item.jp-mod-selected {
  color: var(--jp-ui-inverse-font-color1);
  background: var(--jp-brand-color1);
}

.jp-DirListing-item.jp-mod-dropTarget {
  background: var(--jp-brand-color3);
}

.jp-DirListing-item:hover:not(.jp-mod-selected) {
  background: var(--jp-layout-color2);
}

.jp-DirListing-itemIcon {
  flex: 0 0 20px;
  margin-right: 4px;
}

.jp-DirListing-itemText {
  flex: 1 0 64px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  user-select: none;
}

.jp-DirListing-itemText:focus {
  outline-width: 2px;
  outline-color: var(--jp-inverse-layout-color1);
  outline-style: solid;
  outline-offset: 1px;
}

.jp-DirListing-item.jp-mod-selected .jp-DirListing-itemText:focus {
  outline-color: var(--jp-layout-color1);
}

.jp-DirListing-itemModified {
  flex: 0 0 125px;
  text-align: right;
}

.jp-DirListing-itemFileSize {
  flex: 0 0 90px;
  text-align: right;
}

.jp-DirListing-editor {
  flex: 1 0 64px;
  outline: none;
  border: none;
  color: var(--jp-ui-font-color1);
  background-color: var(--jp-layout-color1);
}

.jp-DirListing-item.jp-mod-running .jp-DirListing-itemIcon::before {
  color: var(--jp-success-color1);
  content: '\25CF';
  font-size: 8px;
  position: absolute;
  left: -8px;
}

.jp-DirListing-item.jp-mod-running.jp-mod-selected
  .jp-DirListing-itemIcon::before {
  color: var(--jp-ui-inverse-font-color1);
}

.jp-DirListing-item.lm-mod-drag-image,
.jp-DirListing-item.jp-mod-selected.lm-mod-drag-image {
  font-size: var(--jp-ui-font-size1);
  padding-left: 4px;
  margin-left: 4px;
  width: 160px;
  background-color: var(--jp-ui-inverse-font-color2);
  box-shadow: var(--jp-elevation-z2);
  border-radius: 0;
  color: var(--jp-ui-font-color1);
  transform: translateX(-40%) translateY(-58%);
}

.jp-Document {
  min-width: 120px;
  min-height: 120px;
  outline: none;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Main OutputArea
| OutputArea has a list of Outputs
|----------------------------------------------------------------------------*/

.jp-OutputArea {
  overflow-y: auto;
}

.jp-OutputArea-child {
  display: table;
  table-layout: fixed;
  width: 100%;
  overflow: hidden;
}

.jp-OutputPrompt {
  width: var(--jp-cell-prompt-width);
  color: var(--jp-cell-outprompt-font-color);
  font-family: var(--jp-cell-prompt-font-family);
  padding: var(--jp-code-padding);
  letter-spacing: var(--jp-cell-prompt-letter-spacing);
  line-height: var(--jp-code-line-height);
  font-size: var(--jp-code-font-size);
  border: var(--jp-border-width) solid transparent;
  opacity: var(--jp-cell-prompt-opacity);

  /* Right align prompt text, don't wrap to handle large prompt numbers */
  text-align: right;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;

  /* Disable text selection */
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

.jp-OutputArea-prompt {
  display: table-cell;
  vertical-align: top;
}

.jp-OutputArea-output {
  display: table-cell;
  width: 100%;
  height: auto;
  overflow: auto;
  user-select: text;
  -moz-user-select: text;
  -webkit-user-select: text;
  -ms-user-select: text;
}

.jp-OutputArea .jp-RenderedText {
  padding-left: 1ch;
}

/**
 * Prompt overlay.
 */

.jp-OutputArea-promptOverlay {
  position: absolute;
  top: 0;
  width: var(--jp-cell-prompt-width);
  height: 100%;
  opacity: 0.5;
}

.jp-OutputArea-promptOverlay:hover {
  background: var(--jp-layout-color2);
  box-shadow: inset 0 0 1px var(--jp-inverse-layout-color0);
  cursor: zoom-out;
}

.jp-mod-outputsScrolled .jp-OutputArea-promptOverlay:hover {
  cursor: zoom-in;
}

/**
 * Isolated output.
 */
.jp-OutputArea-output.jp-mod-isolated {
  width: 100%;
  display: block;
}

/*
When drag events occur, `lm-mod-override-cursor` is added to the body.
Because iframes steal all cursor events, the following two rules are necessary
to suppress pointer events while resize drags are occurring. There may be a
better solution to this problem.
*/
body.lm-mod-override-cursor .jp-OutputArea-output.jp-mod-isolated {
  position: relative;
}

body.lm-mod-override-cursor .jp-OutputArea-output.jp-mod-isolated::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: transparent;
}

/* pre */

.jp-OutputArea-output pre {
  border: none;
  margin: 0;
  padding: 0;
  overflow-x: auto;
  overflow-y: auto;
  word-break: break-all;
  word-wrap: break-word;
  white-space: pre-wrap;
}

/* tables */

.jp-OutputArea-output.jp-RenderedHTMLCommon table {
  margin-left: 0;
  margin-right: 0;
}

/* description lists */

.jp-OutputArea-output dl,
.jp-OutputArea-output dt,
.jp-OutputArea-output dd {
  display: block;
}

.jp-OutputArea-output dl {
  width: 100%;
  overflow: hidden;
  padding: 0;
  margin: 0;
}

.jp-OutputArea-output dt {
  font-weight: bold;
  float: left;
  width: 20%;
  padding: 0;
  margin: 0;
}

.jp-OutputArea-output dd {
  float: left;
  width: 80%;
  padding: 0;
  margin: 0;
}

.jp-TrimmedOutputs pre {
  background: var(--jp-layout-color3);
  font-size: calc(var(--jp-code-font-size) * 1.4);
  text-align: center;
  text-transform: uppercase;
}

/* Hide the gutter in case of
 *  - nested output areas (e.g. in the case of output widgets)
 *  - mirrored output areas
 */
.jp-OutputArea .jp-OutputArea .jp-OutputArea-prompt {
  display: none;
}

/* Hide empty lines in the output area, for instance due to cleared widgets */
.jp-OutputArea-prompt:empty {
  padding: 0;
  border: 0;
}

/*-----------------------------------------------------------------------------
| executeResult is added to any Output-result for the display of the object
| returned by a cell
|----------------------------------------------------------------------------*/

.jp-OutputArea-output.jp-OutputArea-executeResult {
  margin-left: 0;
  width: 100%;
}

/* Text output with the Out[] prompt needs a top padding to match the
 * alignment of the Out[] prompt itself.
 */
.jp-OutputArea-executeResult .jp-RenderedText.jp-OutputArea-output {
  padding-top: var(--jp-code-padding);
  border-top: var(--jp-border-width) solid transparent;
}

/*-----------------------------------------------------------------------------
| The Stdin output
|----------------------------------------------------------------------------*/

.jp-Stdin-prompt {
  color: var(--jp-content-font-color0);
  padding-right: var(--jp-code-padding);
  vertical-align: baseline;
  flex: 0 0 auto;
}

.jp-Stdin-input {
  font-family: var(--jp-code-font-family);
  font-size: inherit;
  color: inherit;
  background-color: inherit;
  width: 42%;
  min-width: 200px;

  /* make sure input baseline aligns with prompt */
  vertical-align: baseline;

  /* padding + margin = 0.5em between prompt and cursor */
  padding: 0 0.25em;
  margin: 0 0.25em;
  flex: 0 0 70%;
}

.jp-Stdin-input::placeholder {
  opacity: 0;
}

.jp-Stdin-input:focus {
  box-shadow: none;
}

.jp-Stdin-input:focus::placeholder {
  opacity: 1;
}

/*-----------------------------------------------------------------------------
| Output Area View
|----------------------------------------------------------------------------*/

.jp-LinkedOutputView .jp-OutputArea {
  height: 100%;
  display: block;
}

.jp-LinkedOutputView .jp-OutputArea-output:only-child {
  height: 100%;
}

/*-----------------------------------------------------------------------------
| Printing
|----------------------------------------------------------------------------*/

@media print {
  .jp-OutputArea-child {
    break-inside: avoid-page;
  }
}

/*-----------------------------------------------------------------------------
| Mobile
|----------------------------------------------------------------------------*/
@media only screen and (max-width: 760px) {
  .jp-OutputPrompt {
    display: table-row;
    text-align: left;
  }

  .jp-OutputArea-child .jp-OutputArea-output {
    display: table-row;
    margin-left: var(--jp-notebook-padding);
  }
}

/* Trimmed outputs warning */
.jp-TrimmedOutputs > a {
  margin: 10px;
  text-decoration: none;
  cursor: pointer;
}

.jp-TrimmedOutputs > a:hover {
  text-decoration: none;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Table of Contents
|----------------------------------------------------------------------------*/

:root {
  --jp-private-toc-active-width: 4px;
}

.jp-TableOfContents {
  display: flex;
  flex-direction: column;
  background: var(--jp-layout-color1);
  color: var(--jp-ui-font-color1);
  font-size: var(--jp-ui-font-size1);
  height: 100%;
}

.jp-TableOfContents-placeholder {
  text-align: center;
}

.jp-TableOfContents-placeholderContent {
  color: var(--jp-content-font-color2);
  padding: 8px;
}

.jp-TableOfContents-placeholderContent > h3 {
  margin-bottom: var(--jp-content-heading-margin-bottom);
}

.jp-TableOfContents .jp-SidePanel-content {
  overflow-y: auto;
}

.jp-TableOfContents-tree {
  margin: 4px;
}

.jp-TableOfContents ol {
  list-style-type: none;
}

/* stylelint-disable-next-line selector-max-type */
.jp-TableOfContents li > ol {
  /* Align left border with triangle icon center */
  padding-left: 11px;
}

.jp-TableOfContents-content {
  /* left margin for the active heading indicator */
  margin: 0 0 0 var(--jp-private-toc-active-width);
  padding: 0;
  background-color: var(--jp-layout-color1);
}

.jp-tocItem {
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

.jp-tocItem-heading {
  display: flex;
  cursor: pointer;
}

.jp-tocItem-heading:hover {
  background-color: var(--jp-layout-color2);
}

.jp-tocItem-content {
  display: block;
  padding: 4px 0;
  white-space: nowrap;
  text-overflow: ellipsis;
  overflow-x: hidden;
}

.jp-tocItem-collapser {
  height: 20px;
  margin: 2px 2px 0;
  padding: 0;
  background: none;
  border: none;
  cursor: pointer;
}

.jp-tocItem-collapser:hover {
  background-color: var(--jp-layout-color3);
}

/* Active heading indicator */

.jp-tocItem-heading::before {
  content: ' ';
  background: transparent;
  width: var(--jp-private-toc-active-width);
  height: 24px;
  position: absolute;
  left: 0;
  border-radius: var(--jp-border-radius);
}

.jp-tocItem-heading.jp-tocItem-active::before {
  background-color: var(--jp-brand-color1);
}

.jp-tocItem-heading:hover.jp-tocItem-active::before {
  background: var(--jp-brand-color0);
  opacity: 1;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-Collapser {
  flex: 0 0 var(--jp-cell-collapser-width);
  padding: 0;
  margin: 0;
  border: none;
  outline: none;
  background: transparent;
  border-radius: var(--jp-border-radius);
  opacity: 1;
}

.jp-Collapser-child {
  display: block;
  width: 100%;
  box-sizing: border-box;

  /* height: 100% doesn't work because the height of its parent is computed from content */
  position: absolute;
  top: 0;
  bottom: 0;
}

/*-----------------------------------------------------------------------------
| Printing
|----------------------------------------------------------------------------*/

/*
Hiding collapsers in print mode.

Note: input and output wrappers have "display: block" propery in print mode.
*/

@media print {
  .jp-Collapser {
    display: none;
  }
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Header/Footer
|----------------------------------------------------------------------------*/

/* Hidden by zero height by default */
.jp-CellHeader,
.jp-CellFooter {
  height: 0;
  width: 100%;
  padding: 0;
  margin: 0;
  border: none;
  outline: none;
  background: transparent;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Input
|----------------------------------------------------------------------------*/

/* All input areas */
.jp-InputArea {
  display: table;
  table-layout: fixed;
  width: 100%;
  overflow: hidden;
}

.jp-InputArea-editor {
  display: table-cell;
  overflow: hidden;
  vertical-align: top;

  /* This is the non-active, default styling */
  border: var(--jp-border-width) solid var(--jp-cell-editor-border-color);
  border-radius: 0;
  background: var(--jp-cell-editor-background);
}

.jp-InputPrompt {
  display: table-cell;
  vertical-align: top;
  width: var(--jp-cell-prompt-width);
  color: var(--jp-cell-inprompt-font-color);
  font-family: var(--jp-cell-prompt-font-family);
  padding: var(--jp-code-padding);
  letter-spacing: var(--jp-cell-prompt-letter-spacing);
  opacity: var(--jp-cell-prompt-opacity);
  line-height: var(--jp-code-line-height);
  font-size: var(--jp-code-font-size);
  border: var(--jp-border-width) solid transparent;

  /* Right align prompt text, don't wrap to handle large prompt numbers */
  text-align: right;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;

  /* Disable text selection */
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

/*-----------------------------------------------------------------------------
| Mobile
|----------------------------------------------------------------------------*/
@media only screen and (max-width: 760px) {
  .jp-InputArea-editor {
    display: table-row;
    margin-left: var(--jp-notebook-padding);
  }

  .jp-InputPrompt {
    display: table-row;
    text-align: left;
  }
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Placeholder
|----------------------------------------------------------------------------*/

.jp-Placeholder {
  display: table;
  table-layout: fixed;
  width: 100%;
}

.jp-Placeholder-prompt {
  display: table-cell;
  box-sizing: border-box;
}

.jp-Placeholder-content {
  display: table-cell;
  padding: 4px 6px;
  border: 1px solid transparent;
  border-radius: 0;
  background: none;
  box-sizing: border-box;
  cursor: pointer;
}

.jp-Placeholder-contentContainer {
  display: flex;
}

.jp-Placeholder-content:hover,
.jp-InputPlaceholder > .jp-Placeholder-content:hover {
  border-color: var(--jp-layout-color3);
}

.jp-Placeholder-content .jp-MoreHorizIcon {
  width: 32px;
  height: 16px;
  border: 1px solid transparent;
  border-radius: var(--jp-border-radius);
}

.jp-Placeholder-content .jp-MoreHorizIcon:hover {
  border: 1px solid var(--jp-border-color1);
  box-shadow: 0 0 2px 0 rgba(0, 0, 0, 0.25);
  background-color: var(--jp-layout-color0);
}

.jp-PlaceholderText {
  white-space: nowrap;
  overflow-x: hidden;
  color: var(--jp-inverse-layout-color3);
  font-family: var(--jp-code-font-family);
}

.jp-InputPlaceholder > .jp-Placeholder-content {
  border-color: var(--jp-cell-editor-border-color);
  background: var(--jp-cell-editor-background);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Private CSS variables
|----------------------------------------------------------------------------*/

:root {
  --jp-private-cell-scrolling-output-offset: 5px;
}

/*-----------------------------------------------------------------------------
| Cell
|----------------------------------------------------------------------------*/

.jp-Cell {
  padding: var(--jp-cell-padding);
  margin: 0;
  border: none;
  outline: none;
  background: transparent;
}

/*-----------------------------------------------------------------------------
| Common input/output
|----------------------------------------------------------------------------*/

.jp-Cell-inputWrapper,
.jp-Cell-outputWrapper {
  display: flex;
  flex-direction: row;
  padding: 0;
  margin: 0;

  /* Added to reveal the box-shadow on the input and output collapsers. */
  overflow: visible;
}

/* Only input/output areas inside cells */
.jp-Cell-inputArea,
.jp-Cell-outputArea {
  flex: 1 1 auto;
}

/*-----------------------------------------------------------------------------
| Collapser
|----------------------------------------------------------------------------*/

/* Make the output collapser disappear when there is not output, but do so
 * in a manner that leaves it in the layout and preserves its width.
 */
.jp-Cell.jp-mod-noOutputs .jp-Cell-outputCollapser {
  border: none !important;
  background: transparent !important;
}

.jp-Cell:not(.jp-mod-noOutputs) .jp-Cell-outputCollapser {
  min-height: var(--jp-cell-collapser-min-height);
}

/*-----------------------------------------------------------------------------
| Output
|----------------------------------------------------------------------------*/

/* Put a space between input and output when there IS output */
.jp-Cell:not(.jp-mod-noOutputs) .jp-Cell-outputWrapper {
  margin-top: 5px;
}

.jp-CodeCell.jp-mod-outputsScrolled .jp-Cell-outputArea {
  overflow-y: auto;
  max-height: 24em;
  margin-left: var(--jp-private-cell-scrolling-output-offset);
  resize: vertical;
}

.jp-CodeCell.jp-mod-outputsScrolled .jp-Cell-outputArea[style*='height'] {
  max-height: unset;
}

.jp-CodeCell.jp-mod-outputsScrolled .jp-Cell-outputArea::after {
  content: ' ';
  box-shadow: inset 0 0 6px 2px rgb(0 0 0 / 30%);
  width: 100%;
  height: 100%;
  position: sticky;
  bottom: 0;
  top: 0;
  margin-top: -50%;
  float: left;
  display: block;
  pointer-events: none;
}

.jp-CodeCell.jp-mod-outputsScrolled .jp-OutputArea-child {
  padding-top: 6px;
}

.jp-CodeCell.jp-mod-outputsScrolled .jp-OutputArea-prompt {
  width: calc(
    var(--jp-cell-prompt-width) - var(--jp-private-cell-scrolling-output-offset)
  );
}

.jp-CodeCell.jp-mod-outputsScrolled .jp-OutputArea-promptOverlay {
  left: calc(-1 * var(--jp-private-cell-scrolling-output-offset));
}

/*-----------------------------------------------------------------------------
| CodeCell
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| MarkdownCell
|----------------------------------------------------------------------------*/

.jp-MarkdownOutput {
  display: table-cell;
  width: 100%;
  margin-top: 0;
  margin-bottom: 0;
  padding-left: var(--jp-code-padding);
}

.jp-MarkdownOutput.jp-RenderedHTMLCommon {
  overflow: auto;
}

/* collapseHeadingButton (show always if hiddenCellsButton is _not_ shown) */
.jp-collapseHeadingButton {
  display: flex;
  min-height: var(--jp-cell-collapser-min-height);
  font-size: var(--jp-code-font-size);
  position: absolute;
  background-color: transparent;
  background-size: 25px;
  background-repeat: no-repeat;
  background-position-x: center;
  background-position-y: top;
  background-image: var(--jp-icon-caret-down);
  right: 0;
  top: 0;
  bottom: 0;
}

.jp-collapseHeadingButton.jp-mod-collapsed {
  background-image: var(--jp-icon-caret-right);
}

/*
 set the container font size to match that of content
 so that the nested collapse buttons have the right size
*/
.jp-MarkdownCell .jp-InputPrompt {
  font-size: var(--jp-content-font-size1);
}

/*
  Align collapseHeadingButton with cell top header
  The font sizes are identical to the ones in packages/rendermime/style/base.css
*/
.jp-mod-rendered .jp-collapseHeadingButton[data-heading-level='1'] {
  font-size: var(--jp-content-font-size5);
  background-position-y: calc(0.3 * var(--jp-content-font-size5));
}

.jp-mod-rendered .jp-collapseHeadingButton[data-heading-level='2'] {
  font-size: var(--jp-content-font-size4);
  background-position-y: calc(0.3 * var(--jp-content-font-size4));
}

.jp-mod-rendered .jp-collapseHeadingButton[data-heading-level='3'] {
  font-size: var(--jp-content-font-size3);
  background-position-y: calc(0.3 * var(--jp-content-font-size3));
}

.jp-mod-rendered .jp-collapseHeadingButton[data-heading-level='4'] {
  font-size: var(--jp-content-font-size2);
  background-position-y: calc(0.3 * var(--jp-content-font-size2));
}

.jp-mod-rendered .jp-collapseHeadingButton[data-heading-level='5'] {
  font-size: var(--jp-content-font-size1);
  background-position-y: top;
}

.jp-mod-rendered .jp-collapseHeadingButton[data-heading-level='6'] {
  font-size: var(--jp-content-font-size0);
  background-position-y: top;
}

/* collapseHeadingButton (show only on (hover,active) if hiddenCellsButton is shown) */
.jp-Notebook.jp-mod-showHiddenCellsButton .jp-collapseHeadingButton {
  display: none;
}

.jp-Notebook.jp-mod-showHiddenCellsButton
  :is(.jp-MarkdownCell:hover, .jp-mod-active)
  .jp-collapseHeadingButton {
  display: flex;
}

/* showHiddenCellsButton (only show if jp-mod-showHiddenCellsButton is set, which
is a consequence of the showHiddenCellsButton option in Notebook Settings)*/
.jp-Notebook.jp-mod-showHiddenCellsButton .jp-showHiddenCellsButton {
  margin-left: calc(var(--jp-cell-prompt-width) + 2 * var(--jp-code-padding));
  margin-top: var(--jp-code-padding);
  border: 1px solid var(--jp-border-color2);
  background-color: var(--jp-border-color3) !important;
  color: var(--jp-content-font-color0) !important;
  display: flex;
}

.jp-Notebook.jp-mod-showHiddenCellsButton .jp-showHiddenCellsButton:hover {
  background-color: var(--jp-border-color2) !important;
}

.jp-showHiddenCellsButton {
  display: none;
}

/*-----------------------------------------------------------------------------
| Printing
|----------------------------------------------------------------------------*/

/*
Using block instead of flex to allow the use of the break-inside CSS property for
cell outputs.
*/

@media print {
  .jp-Cell-inputWrapper,
  .jp-Cell-outputWrapper {
    display: block;
  }
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Variables
|----------------------------------------------------------------------------*/

:root {
  --jp-notebook-toolbar-padding: 2px 5px 2px 2px;
}

/*-----------------------------------------------------------------------------

/*-----------------------------------------------------------------------------
| Styles
|----------------------------------------------------------------------------*/

.jp-NotebookPanel-toolbar {
  padding: var(--jp-notebook-toolbar-padding);

  /* disable paint containment from lumino 2.0 default strict CSS containment */
  contain: style size !important;
}

.jp-Toolbar-item.jp-Notebook-toolbarCellType .jp-select-wrapper.jp-mod-focused {
  border: none;
  box-shadow: none;
}

.jp-Notebook-toolbarCellTypeDropdown select {
  height: 24px;
  font-size: var(--jp-ui-font-size1);
  line-height: 14px;
  border-radius: 0;
  display: block;
}

.jp-Notebook-toolbarCellTypeDropdown span {
  top: 5px !important;
}

.jp-Toolbar-responsive-popup {
  position: absolute;
  height: fit-content;
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: flex-end;
  border-bottom: var(--jp-border-width) solid var(--jp-toolbar-border-color);
  box-shadow: var(--jp-toolbar-box-shadow);
  background: var(--jp-toolbar-background);
  min-height: var(--jp-toolbar-micro-height);
  padding: var(--jp-notebook-toolbar-padding);
  z-index: 1;
  right: 0;
  top: 0;
}

.jp-Toolbar > .jp-Toolbar-responsive-opener {
  margin-left: auto;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Variables
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------

/*-----------------------------------------------------------------------------
| Styles
|----------------------------------------------------------------------------*/

.jp-Notebook-ExecutionIndicator {
  position: relative;
  display: inline-block;
  height: 100%;
  z-index: 9997;
}

.jp-Notebook-ExecutionIndicator-tooltip {
  visibility: hidden;
  height: auto;
  width: max-content;
  width: -moz-max-content;
  background-color: var(--jp-layout-color2);
  color: var(--jp-ui-font-color1);
  text-align: justify;
  border-radius: 6px;
  padding: 0 5px;
  position: fixed;
  display: table;
}

.jp-Notebook-ExecutionIndicator-tooltip.up {
  transform: translateX(-50%) translateY(-100%) translateY(-32px);
}

.jp-Notebook-ExecutionIndicator-tooltip.down {
  transform: translateX(calc(-100% + 16px)) translateY(5px);
}

.jp-Notebook-ExecutionIndicator-tooltip.hidden {
  display: none;
}

.jp-Notebook-ExecutionIndicator:hover .jp-Notebook-ExecutionIndicator-tooltip {
  visibility: visible;
}

.jp-Notebook-ExecutionIndicator span {
  font-size: var(--jp-ui-font-size1);
  font-family: var(--jp-ui-font-family);
  color: var(--jp-ui-font-color1);
  line-height: 24px;
  display: block;
}

.jp-Notebook-ExecutionIndicator-progress-bar {
  display: flex;
  justify-content: center;
  height: 100%;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

/*
 * Execution indicator
 */
.jp-tocItem-content::after {
  content: '';

  /* Must be identical to form a circle */
  width: 12px;
  height: 12px;
  background: none;
  border: none;
  position: absolute;
  right: 0;
}

.jp-tocItem-content[data-running='0']::after {
  border-radius: 50%;
  border: var(--jp-border-width) solid var(--jp-inverse-layout-color3);
  background: none;
}

.jp-tocItem-content[data-running='1']::after {
  border-radius: 50%;
  border: var(--jp-border-width) solid var(--jp-inverse-layout-color3);
  background-color: var(--jp-inverse-layout-color3);
}

.jp-tocItem-content[data-running='0'],
.jp-tocItem-content[data-running='1'] {
  margin-right: 12px;
}

/*
 * Copyright (c) Jupyter Development Team.
 * Distributed under the terms of the Modified BSD License.
 */

.jp-Notebook-footer {
  height: 27px;
  margin-left: calc(
    var(--jp-cell-prompt-width) + var(--jp-cell-collapser-width) +
      var(--jp-cell-padding)
  );
  width: calc(
    100% -
      (
        var(--jp-cell-prompt-width) + var(--jp-cell-collapser-width) +
          var(--jp-cell-padding) + var(--jp-cell-padding)
      )
  );
  border: var(--jp-border-width) solid var(--jp-cell-editor-border-color);
  color: var(--jp-ui-font-color3);
  margin-top: 6px;
  background: none;
  cursor: pointer;
}

.jp-Notebook-footer:focus {
  border-color: var(--jp-cell-editor-active-border-color);
}

/* For devices that support hovering, hide footer until hover */
@media (hover: hover) {
  .jp-Notebook-footer {
    opacity: 0;
  }

  .jp-Notebook-footer:focus,
  .jp-Notebook-footer:hover {
    opacity: 1;
  }
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Imports
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| CSS variables
|----------------------------------------------------------------------------*/

:root {
  --jp-side-by-side-output-size: 1fr;
  --jp-side-by-side-resized-cell: var(--jp-side-by-side-output-size);
  --jp-private-notebook-dragImage-width: 304px;
  --jp-private-notebook-dragImage-height: 36px;
  --jp-private-notebook-selected-color: var(--md-blue-400);
  --jp-private-notebook-active-color: var(--md-green-400);
}

/*-----------------------------------------------------------------------------
| Notebook
|----------------------------------------------------------------------------*/

/* stylelint-disable selector-max-class */

.jp-NotebookPanel {
  display: block;
  height: 100%;
}

.jp-NotebookPanel.jp-Document {
  min-width: 240px;
  min-height: 120px;
}

.jp-Notebook {
  padding: var(--jp-notebook-padding);
  outline: none;
  overflow: auto;
  background: var(--jp-layout-color0);
}

.jp-Notebook.jp-mod-scrollPastEnd::after {
  display: block;
  content: '';
  min-height: var(--jp-notebook-scroll-padding);
}

.jp-MainAreaWidget-ContainStrict .jp-Notebook * {
  contain: strict;
}

.jp-Notebook .jp-Cell {
  overflow: visible;
}

.jp-Notebook .jp-Cell .jp-InputPrompt {
  cursor: move;
}

/*-----------------------------------------------------------------------------
| Notebook state related styling
|
| The notebook and cells each have states, here are the possibilities:
|
| - Notebook
|   - Command
|   - Edit
| - Cell
|   - None
|   - Active (only one can be active)
|   - Selected (the cells actions are applied to)
|   - Multiselected (when multiple selected, the cursor)
|   - No outputs
|----------------------------------------------------------------------------*/

/* Command or edit modes */

.jp-Notebook .jp-Cell:not(.jp-mod-active) .jp-InputPrompt {
  opacity: var(--jp-cell-prompt-not-active-opacity);
  color: var(--jp-cell-prompt-not-active-font-color);
}

.jp-Notebook .jp-Cell:not(.jp-mod-active) .jp-OutputPrompt {
  opacity: var(--jp-cell-prompt-not-active-opacity);
  color: var(--jp-cell-prompt-not-active-font-color);
}

/* cell is active */
.jp-Notebook .jp-Cell.jp-mod-active .jp-Collapser {
  background: var(--jp-brand-color1);
}

/* cell is dirty */
.jp-Notebook .jp-Cell.jp-mod-dirty .jp-InputPrompt {
  color: var(--jp-warn-color1);
}

.jp-Notebook .jp-Cell.jp-mod-dirty .jp-InputPrompt::before {
  color: var(--jp-warn-color1);
  content: '•';
}

.jp-Notebook .jp-Cell.jp-mod-active.jp-mod-dirty .jp-Collapser {
  background: var(--jp-warn-color1);
}

/* collapser is hovered */
.jp-Notebook .jp-Cell .jp-Collapser:hover {
  box-shadow: var(--jp-elevation-z2);
  background: var(--jp-brand-color1);
  opacity: var(--jp-cell-collapser-not-active-hover-opacity);
}

/* cell is active and collapser is hovered */
.jp-Notebook .jp-Cell.jp-mod-active .jp-Collapser:hover {
  background: var(--jp-brand-color0);
  opacity: 1;
}

/* Command mode */

.jp-Notebook.jp-mod-commandMode .jp-Cell.jp-mod-selected {
  background: var(--jp-notebook-multiselected-color);
}

.jp-Notebook.jp-mod-commandMode
  .jp-Cell.jp-mod-active.jp-mod-selected:not(.jp-mod-multiSelected) {
  background: transparent;
}

/* Edit mode */

.jp-Notebook.jp-mod-editMode .jp-Cell.jp-mod-active .jp-InputArea-editor {
  border: var(--jp-border-width) solid var(--jp-cell-editor-active-border-color);
  box-shadow: var(--jp-input-box-shadow);
  background-color: var(--jp-cell-editor-active-background);
}

/*-----------------------------------------------------------------------------
| Notebook drag and drop
|----------------------------------------------------------------------------*/

.jp-Notebook-cell.jp-mod-dropSource {
  opacity: 0.5;
}

.jp-Notebook-cell.jp-mod-dropTarget,
.jp-Notebook.jp-mod-commandMode
  .jp-Notebook-cell.jp-mod-active.jp-mod-selected.jp-mod-dropTarget {
  border-top-color: var(--jp-private-notebook-selected-color);
  border-top-style: solid;
  border-top-width: 2px;
}

.jp-dragImage {
  display: block;
  flex-direction: row;
  width: var(--jp-private-notebook-dragImage-width);
  height: var(--jp-private-notebook-dragImage-height);
  border: var(--jp-border-width) solid var(--jp-cell-editor-border-color);
  background: var(--jp-cell-editor-background);
  overflow: visible;
}

.jp-dragImage-singlePrompt {
  box-shadow: 2px 2px 4px 0 rgba(0, 0, 0, 0.12);
}

.jp-dragImage .jp-dragImage-content {
  flex: 1 1 auto;
  z-index: 2;
  font-size: var(--jp-code-font-size);
  font-family: var(--jp-code-font-family);
  line-height: var(--jp-code-line-height);
  padding: var(--jp-code-padding);
  border: var(--jp-border-width) solid var(--jp-cell-editor-border-color);
  background: var(--jp-cell-editor-background-color);
  color: var(--jp-content-font-color3);
  text-align: left;
  margin: 4px 4px 4px 0;
}

.jp-dragImage .jp-dragImage-prompt {
  flex: 0 0 auto;
  min-width: 36px;
  color: var(--jp-cell-inprompt-font-color);
  padding: var(--jp-code-padding);
  padding-left: 12px;
  font-family: var(--jp-cell-prompt-font-family);
  letter-spacing: var(--jp-cell-prompt-letter-spacing);
  line-height: 1.9;
  font-size: var(--jp-code-font-size);
  border: var(--jp-border-width) solid transparent;
}

.jp-dragImage-multipleBack {
  z-index: -1;
  position: absolute;
  height: 32px;
  width: 300px;
  top: 8px;
  left: 8px;
  background: var(--jp-layout-color2);
  border: var(--jp-border-width) solid var(--jp-input-border-color);
  box-shadow: 2px 2px 4px 0 rgba(0, 0, 0, 0.12);
}

/*-----------------------------------------------------------------------------
| Cell toolbar
|----------------------------------------------------------------------------*/

.jp-NotebookTools {
  display: block;
  min-width: var(--jp-sidebar-min-width);
  color: var(--jp-ui-font-color1);
  background: var(--jp-layout-color1);

  /* This is needed so that all font sizing of children done in ems is
    * relative to this base size */
  font-size: var(--jp-ui-font-size1);
  overflow: auto;
}

.jp-ActiveCellTool {
  padding: 12px 0;
  display: flex;
}

.jp-ActiveCellTool-Content {
  flex: 1 1 auto;
}

.jp-ActiveCellTool .jp-ActiveCellTool-CellContent {
  background: var(--jp-cell-editor-background);
  border: var(--jp-border-width) solid var(--jp-cell-editor-border-color);
  border-radius: 0;
  min-height: 29px;
}

.jp-ActiveCellTool .jp-InputPrompt {
  min-width: calc(var(--jp-cell-prompt-width) * 0.75);
}

.jp-ActiveCellTool-CellContent > pre {
  padding: 5px 4px;
  margin: 0;
  white-space: normal;
}

.jp-MetadataEditorTool {
  flex-direction: column;
  padding: 12px 0;
}

.jp-RankedPanel > :not(:first-child) {
  margin-top: 12px;
}

.jp-KeySelector select.jp-mod-styled {
  font-size: var(--jp-ui-font-size1);
  color: var(--jp-ui-font-color0);
  border: var(--jp-border-width) solid var(--jp-border-color1);
}

.jp-KeySelector label,
.jp-MetadataEditorTool label,
.jp-NumberSetter label {
  line-height: 1.4;
}

.jp-NotebookTools .jp-select-wrapper {
  margin-top: 4px;
  margin-bottom: 0;
}

.jp-NumberSetter input {
  width: 100%;
  margin-top: 4px;
}

.jp-NotebookTools .jp-Collapse {
  margin-top: 16px;
}

/*-----------------------------------------------------------------------------
| Presentation Mode (.jp-mod-presentationMode)
|----------------------------------------------------------------------------*/

.jp-mod-presentationMode .jp-Notebook {
  --jp-content-font-size1: var(--jp-content-presentation-font-size1);
  --jp-code-font-size: var(--jp-code-presentation-font-size);
}

.jp-mod-presentationMode .jp-Notebook .jp-Cell .jp-InputPrompt,
.jp-mod-presentationMode .jp-Notebook .jp-Cell .jp-OutputPrompt {
  flex: 0 0 110px;
}

/*-----------------------------------------------------------------------------
| Side-by-side Mode (.jp-mod-sideBySide)
|----------------------------------------------------------------------------*/
.jp-mod-sideBySide.jp-Notebook .jp-Notebook-cell {
  margin-top: 3em;
  margin-bottom: 3em;
  margin-left: 5%;
  margin-right: 5%;
}

.jp-mod-sideBySide.jp-Notebook .jp-CodeCell {
  display: grid;
  grid-template-columns: minmax(0, 1fr) min-content minmax(
      0,
      var(--jp-side-by-side-output-size)
    );
  grid-template-rows: auto minmax(0, 1fr) auto;
  grid-template-areas:
    'header header header'
    'input handle output'
    'footer footer footer';
}

.jp-mod-sideBySide.jp-Notebook .jp-CodeCell.jp-mod-resizedCell {
  grid-template-columns: minmax(0, 1fr) min-content minmax(
      0,
      var(--jp-side-by-side-resized-cell)
    );
}

.jp-mod-sideBySide.jp-Notebook .jp-CodeCell .jp-CellHeader {
  grid-area: header;
}

.jp-mod-sideBySide.jp-Notebook .jp-CodeCell .jp-Cell-inputWrapper {
  grid-area: input;
}

.jp-mod-sideBySide.jp-Notebook .jp-CodeCell .jp-Cell-outputWrapper {
  /* overwrite the default margin (no vertical separation needed in side by side move */
  margin-top: 0;
  grid-area: output;
}

.jp-mod-sideBySide.jp-Notebook .jp-CodeCell .jp-CellFooter {
  grid-area: footer;
}

.jp-mod-sideBySide.jp-Notebook .jp-CodeCell .jp-CellResizeHandle {
  grid-area: handle;
  user-select: none;
  display: block;
  height: 100%;
  cursor: ew-resize;
  padding: 0 var(--jp-cell-padding);
}

.jp-mod-sideBySide.jp-Notebook .jp-CodeCell .jp-CellResizeHandle::after {
  content: '';
  display: block;
  background: var(--jp-border-color2);
  height: 100%;
  width: 5px;
}

.jp-mod-sideBySide.jp-Notebook
  .jp-CodeCell.jp-mod-resizedCell
  .jp-CellResizeHandle::after {
  background: var(--jp-border-color0);
}

.jp-CellResizeHandle {
  display: none;
}

/*-----------------------------------------------------------------------------
| Placeholder
|----------------------------------------------------------------------------*/

.jp-Cell-Placeholder {
  padding-left: 55px;
}

.jp-Cell-Placeholder-wrapper {
  background: #fff;
  border: 1px solid;
  border-color: #e5e6e9 #dfe0e4 #d0d1d5;
  border-radius: 4px;
  -webkit-border-radius: 4px;
  margin: 10px 15px;
}

.jp-Cell-Placeholder-wrapper-inner {
  padding: 15px;
  position: relative;
}

.jp-Cell-Placeholder-wrapper-body {
  background-repeat: repeat;
  background-size: 50% auto;
}

.jp-Cell-Placeholder-wrapper-body div {
  background: #f6f7f8;
  background-image: -webkit-linear-gradient(
    left,
    #f6f7f8 0%,
    #edeef1 20%,
    #f6f7f8 40%,
    #f6f7f8 100%
  );
  background-repeat: no-repeat;
  background-size: 800px 104px;
  height: 104px;
  position: absolute;
  right: 15px;
  left: 15px;
  top: 15px;
}

div.jp-Cell-Placeholder-h1 {
  top: 20px;
  height: 20px;
  left: 15px;
  width: 150px;
}

div.jp-Cell-Placeholder-h2 {
  left: 15px;
  top: 50px;
  height: 10px;
  width: 100px;
}

div.jp-Cell-Placeholder-content-1,
div.jp-Cell-Placeholder-content-2,
div.jp-Cell-Placeholder-content-3 {
  left: 15px;
  right: 15px;
  height: 10px;
}

div.jp-Cell-Placeholder-content-1 {
  top: 100px;
}

div.jp-Cell-Placeholder-content-2 {
  top: 120px;
}

div.jp-Cell-Placeholder-content-3 {
  top: 140px;
}

</style>
<style type="text/css">
/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*
The following CSS variables define the main, public API for styling JupyterLab.
These variables should be used by all plugins wherever possible. In other
words, plugins should not define custom colors, sizes, etc unless absolutely
necessary. This enables users to change the visual theme of JupyterLab
by changing these variables.

Many variables appear in an ordered sequence (0,1,2,3). These sequences
are designed to work well together, so for example, `--jp-border-color1` should
be used with `--jp-layout-color1`. The numbers have the following meanings:

* 0: super-primary, reserved for special emphasis
* 1: primary, most important under normal situations
* 2: secondary, next most important under normal situations
* 3: tertiary, next most important under normal situations

Throughout JupyterLab, we are mostly following principles from Google's
Material Design when selecting colors. We are not, however, following
all of MD as it is not optimized for dense, information rich UIs.
*/

:root {
  /* Elevation
   *
   * We style box-shadows using Material Design's idea of elevation. These particular numbers are taken from here:
   *
   * https://github.com/material-components/material-components-web
   * https://material-components-web.appspot.com/elevation.html
   */

  --jp-shadow-base-lightness: 0;
  --jp-shadow-umbra-color: rgba(
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    0.2
  );
  --jp-shadow-penumbra-color: rgba(
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    0.14
  );
  --jp-shadow-ambient-color: rgba(
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    0.12
  );
  --jp-elevation-z0: none;
  --jp-elevation-z1: 0 2px 1px -1px var(--jp-shadow-umbra-color),
    0 1px 1px 0 var(--jp-shadow-penumbra-color),
    0 1px 3px 0 var(--jp-shadow-ambient-color);
  --jp-elevation-z2: 0 3px 1px -2px var(--jp-shadow-umbra-color),
    0 2px 2px 0 var(--jp-shadow-penumbra-color),
    0 1px 5px 0 var(--jp-shadow-ambient-color);
  --jp-elevation-z4: 0 2px 4px -1px var(--jp-shadow-umbra-color),
    0 4px 5px 0 var(--jp-shadow-penumbra-color),
    0 1px 10px 0 var(--jp-shadow-ambient-color);
  --jp-elevation-z6: 0 3px 5px -1px var(--jp-shadow-umbra-color),
    0 6px 10px 0 var(--jp-shadow-penumbra-color),
    0 1px 18px 0 var(--jp-shadow-ambient-color);
  --jp-elevation-z8: 0 5px 5px -3px var(--jp-shadow-umbra-color),
    0 8px 10px 1px var(--jp-shadow-penumbra-color),
    0 3px 14px 2px var(--jp-shadow-ambient-color);
  --jp-elevation-z12: 0 7px 8px -4px var(--jp-shadow-umbra-color),
    0 12px 17px 2px var(--jp-shadow-penumbra-color),
    0 5px 22px 4px var(--jp-shadow-ambient-color);
  --jp-elevation-z16: 0 8px 10px -5px var(--jp-shadow-umbra-color),
    0 16px 24px 2px var(--jp-shadow-penumbra-color),
    0 6px 30px 5px var(--jp-shadow-ambient-color);
  --jp-elevation-z20: 0 10px 13px -6px var(--jp-shadow-umbra-color),
    0 20px 31px 3px var(--jp-shadow-penumbra-color),
    0 8px 38px 7px var(--jp-shadow-ambient-color);
  --jp-elevation-z24: 0 11px 15px -7px var(--jp-shadow-umbra-color),
    0 24px 38px 3px var(--jp-shadow-penumbra-color),
    0 9px 46px 8px var(--jp-shadow-ambient-color);

  /* Borders
   *
   * The following variables, specify the visual styling of borders in JupyterLab.
   */

  --jp-border-width: 1px;
  --jp-border-color0: var(--md-grey-400);
  --jp-border-color1: var(--md-grey-400);
  --jp-border-color2: var(--md-grey-300);
  --jp-border-color3: var(--md-grey-200);
  --jp-inverse-border-color: var(--md-grey-600);
  --jp-border-radius: 2px;

  /* UI Fonts
   *
   * The UI font CSS variables are used for the typography all of the JupyterLab
   * user interface elements that are not directly user generated content.
   *
   * The font sizing here is done assuming that the body font size of --jp-ui-font-size1
   * is applied to a parent element. When children elements, such as headings, are sized
   * in em all things will be computed relative to that body size.
   */

  --jp-ui-font-scale-factor: 1.2;
  --jp-ui-font-size0: 0.83333em;
  --jp-ui-font-size1: 13px; /* Base font size */
  --jp-ui-font-size2: 1.2em;
  --jp-ui-font-size3: 1.44em;
  --jp-ui-font-family: system-ui, -apple-system, blinkmacsystemfont, 'Segoe UI',
    helvetica, arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji',
    'Segoe UI Symbol';

  /*
   * Use these font colors against the corresponding main layout colors.
   * In a light theme, these go from dark to light.
   */

  /* Defaults use Material Design specification */
  --jp-ui-font-color0: rgba(0, 0, 0, 1);
  --jp-ui-font-color1: rgba(0, 0, 0, 0.87);
  --jp-ui-font-color2: rgba(0, 0, 0, 0.54);
  --jp-ui-font-color3: rgba(0, 0, 0, 0.38);

  /*
   * Use these against the brand/accent/warn/error colors.
   * These will typically go from light to darker, in both a dark and light theme.
   */

  --jp-ui-inverse-font-color0: rgba(255, 255, 255, 1);
  --jp-ui-inverse-font-color1: rgba(255, 255, 255, 1);
  --jp-ui-inverse-font-color2: rgba(255, 255, 255, 0.7);
  --jp-ui-inverse-font-color3: rgba(255, 255, 255, 0.5);

  /* Content Fonts
   *
   * Content font variables are used for typography of user generated content.
   *
   * The font sizing here is done assuming that the body font size of --jp-content-font-size1
   * is applied to a parent element. When children elements, such as headings, are sized
   * in em all things will be computed relative to that body size.
   */

  --jp-content-line-height: 1.6;
  --jp-content-font-scale-factor: 1.2;
  --jp-content-font-size0: 0.83333em;
  --jp-content-font-size1: 14px; /* Base font size */
  --jp-content-font-size2: 1.2em;
  --jp-content-font-size3: 1.44em;
  --jp-content-font-size4: 1.728em;
  --jp-content-font-size5: 2.0736em;

  /* This gives a magnification of about 125% in presentation mode over normal. */
  --jp-content-presentation-font-size1: 17px;
  --jp-content-heading-line-height: 1;
  --jp-content-heading-margin-top: 1.2em;
  --jp-content-heading-margin-bottom: 0.8em;
  --jp-content-heading-font-weight: 500;

  /* Defaults use Material Design specification */
  --jp-content-font-color0: rgba(0, 0, 0, 1);
  --jp-content-font-color1: rgba(0, 0, 0, 0.87);
  --jp-content-font-color2: rgba(0, 0, 0, 0.54);
  --jp-content-font-color3: rgba(0, 0, 0, 0.38);
  --jp-content-link-color: var(--md-blue-900);
  --jp-content-font-family: system-ui, -apple-system, blinkmacsystemfont,
    'Segoe UI', helvetica, arial, sans-serif, 'Apple Color Emoji',
    'Segoe UI Emoji', 'Segoe UI Symbol';

  /*
   * Code Fonts
   *
   * Code font variables are used for typography of code and other monospaces content.
   */

  --jp-code-font-size: 13px;
  --jp-code-line-height: 1.3077; /* 17px for 13px base */
  --jp-code-padding: 5px; /* 5px for 13px base, codemirror highlighting needs integer px value */
  --jp-code-font-family-default: menlo, consolas, 'DejaVu Sans Mono', monospace;
  --jp-code-font-family: var(--jp-code-font-family-default);

  /* This gives a magnification of about 125% in presentation mode over normal. */
  --jp-code-presentation-font-size: 16px;

  /* may need to tweak cursor width if you change font size */
  --jp-code-cursor-width0: 1.4px;
  --jp-code-cursor-width1: 2px;
  --jp-code-cursor-width2: 4px;

  /* Layout
   *
   * The following are the main layout colors use in JupyterLab. In a light
   * theme these would go from light to dark.
   */

  --jp-layout-color0: white;
  --jp-layout-color1: white;
  --jp-layout-color2: var(--md-grey-200);
  --jp-layout-color3: var(--md-grey-400);
  --jp-layout-color4: var(--md-grey-600);

  /* Inverse Layout
   *
   * The following are the inverse layout colors use in JupyterLab. In a light
   * theme these would go from dark to light.
   */

  --jp-inverse-layout-color0: #111;
  --jp-inverse-layout-color1: var(--md-grey-900);
  --jp-inverse-layout-color2: var(--md-grey-800);
  --jp-inverse-layout-color3: var(--md-grey-700);
  --jp-inverse-layout-color4: var(--md-grey-600);

  /* Brand/accent */

  --jp-brand-color0: var(--md-blue-900);
  --jp-brand-color1: var(--md-blue-700);
  --jp-brand-color2: var(--md-blue-300);
  --jp-brand-color3: var(--md-blue-100);
  --jp-brand-color4: var(--md-blue-50);
  --jp-accent-color0: var(--md-green-900);
  --jp-accent-color1: var(--md-green-700);
  --jp-accent-color2: var(--md-green-300);
  --jp-accent-color3: var(--md-green-100);

  /* State colors (warn, error, success, info) */

  --jp-warn-color0: var(--md-orange-900);
  --jp-warn-color1: var(--md-orange-700);
  --jp-warn-color2: var(--md-orange-300);
  --jp-warn-color3: var(--md-orange-100);
  --jp-error-color0: var(--md-red-900);
  --jp-error-color1: var(--md-red-700);
  --jp-error-color2: var(--md-red-300);
  --jp-error-color3: var(--md-red-100);
  --jp-success-color0: var(--md-green-900);
  --jp-success-color1: var(--md-green-700);
  --jp-success-color2: var(--md-green-300);
  --jp-success-color3: var(--md-green-100);
  --jp-info-color0: var(--md-cyan-900);
  --jp-info-color1: var(--md-cyan-700);
  --jp-info-color2: var(--md-cyan-300);
  --jp-info-color3: var(--md-cyan-100);

  /* Cell specific styles */

  --jp-cell-padding: 5px;
  --jp-cell-collapser-width: 8px;
  --jp-cell-collapser-min-height: 20px;
  --jp-cell-collapser-not-active-hover-opacity: 0.6;
  --jp-cell-editor-background: var(--md-grey-100);
  --jp-cell-editor-border-color: var(--md-grey-300);
  --jp-cell-editor-box-shadow: inset 0 0 2px var(--md-blue-300);
  --jp-cell-editor-active-background: var(--jp-layout-color0);
  --jp-cell-editor-active-border-color: var(--jp-brand-color1);
  --jp-cell-prompt-width: 64px;
  --jp-cell-prompt-font-family: var(--jp-code-font-family-default);
  --jp-cell-prompt-letter-spacing: 0;
  --jp-cell-prompt-opacity: 1;
  --jp-cell-prompt-not-active-opacity: 0.5;
  --jp-cell-prompt-not-active-font-color: var(--md-grey-700);

  /* A custom blend of MD grey and blue 600
   * See https://meyerweb.com/eric/tools/color-blend/#546E7A:1E88E5:5:hex */
  --jp-cell-inprompt-font-color: #307fc1;

  /* A custom blend of MD grey and orange 600
   * https://meyerweb.com/eric/tools/color-blend/#546E7A:F4511E:5:hex */
  --jp-cell-outprompt-font-color: #bf5b3d;

  /* Notebook specific styles */

  --jp-notebook-padding: 10px;
  --jp-notebook-select-background: var(--jp-layout-color1);
  --jp-notebook-multiselected-color: var(--md-blue-50);

  /* The scroll padding is calculated to fill enough space at the bottom of the
  notebook to show one single-line cell (with appropriate padding) at the top
  when the notebook is scrolled all the way to the bottom. We also subtract one
  pixel so that no scrollbar appears if we have just one single-line cell in the
  notebook. This padding is to enable a 'scroll past end' feature in a notebook.
  */
  --jp-notebook-scroll-padding: calc(
    100% - var(--jp-code-font-size) * var(--jp-code-line-height) -
      var(--jp-code-padding) - var(--jp-cell-padding) - 1px
  );

  /* Rendermime styles */

  --jp-rendermime-error-background: #fdd;
  --jp-rendermime-table-row-background: var(--md-grey-100);
  --jp-rendermime-table-row-hover-background: var(--md-light-blue-50);

  /* Dialog specific styles */

  --jp-dialog-background: rgba(0, 0, 0, 0.25);

  /* Console specific styles */

  --jp-console-padding: 10px;

  /* Toolbar specific styles */

  --jp-toolbar-border-color: var(--jp-border-color1);
  --jp-toolbar-micro-height: 8px;
  --jp-toolbar-background: var(--jp-layout-color1);
  --jp-toolbar-box-shadow: 0 0 2px 0 rgba(0, 0, 0, 0.24);
  --jp-toolbar-header-margin: 4px 4px 0 4px;
  --jp-toolbar-active-background: var(--md-grey-300);

  /* Statusbar specific styles */

  --jp-statusbar-height: 24px;

  /* Input field styles */

  --jp-input-box-shadow: inset 0 0 2px var(--md-blue-300);
  --jp-input-active-background: var(--jp-layout-color1);
  --jp-input-hover-background: var(--jp-layout-color1);
  --jp-input-background: var(--md-grey-100);
  --jp-input-border-color: var(--jp-inverse-border-color);
  --jp-input-active-border-color: var(--jp-brand-color1);
  --jp-input-active-box-shadow-color: rgba(19, 124, 189, 0.3);

  /* General editor styles */

  --jp-editor-selected-background: #d9d9d9;
  --jp-editor-selected-focused-background: #d7d4f0;
  --jp-editor-cursor-color: var(--jp-ui-font-color0);

  /* Code mirror specific styles */

  --jp-mirror-editor-keyword-color: #008000;
  --jp-mirror-editor-atom-color: #88f;
  --jp-mirror-editor-number-color: #080;
  --jp-mirror-editor-def-color: #00f;
  --jp-mirror-editor-variable-color: var(--md-grey-900);
  --jp-mirror-editor-variable-2-color: rgb(0, 54, 109);
  --jp-mirror-editor-variable-3-color: #085;
  --jp-mirror-editor-punctuation-color: #05a;
  --jp-mirror-editor-property-color: #05a;
  --jp-mirror-editor-operator-color: #a2f;
  --jp-mirror-editor-comment-color: #408080;
  --jp-mirror-editor-string-color: #ba2121;
  --jp-mirror-editor-string-2-color: #708;
  --jp-mirror-editor-meta-color: #a2f;
  --jp-mirror-editor-qualifier-color: #555;
  --jp-mirror-editor-builtin-color: #008000;
  --jp-mirror-editor-bracket-color: #997;
  --jp-mirror-editor-tag-color: #170;
  --jp-mirror-editor-attribute-color: #00c;
  --jp-mirror-editor-header-color: blue;
  --jp-mirror-editor-quote-color: #090;
  --jp-mirror-editor-link-color: #00c;
  --jp-mirror-editor-error-color: #f00;
  --jp-mirror-editor-hr-color: #999;

  /*
    RTC user specific colors.
    These colors are used for the cursor, username in the editor,
    and the icon of the user.
  */

  --jp-collaborator-color1: #ffad8e;
  --jp-collaborator-color2: #dac83d;
  --jp-collaborator-color3: #72dd76;
  --jp-collaborator-color4: #00e4d0;
  --jp-collaborator-color5: #45d4ff;
  --jp-collaborator-color6: #e2b1ff;
  --jp-collaborator-color7: #ff9de6;

  /* Vega extension styles */

  --jp-vega-background: white;

  /* Sidebar-related styles */

  --jp-sidebar-min-width: 250px;

  /* Search-related styles */

  --jp-search-toggle-off-opacity: 0.5;
  --jp-search-toggle-hover-opacity: 0.8;
  --jp-search-toggle-on-opacity: 1;
  --jp-search-selected-match-background-color: rgb(245, 200, 0);
  --jp-search-selected-match-color: black;
  --jp-search-unselected-match-background-color: var(
    --jp-inverse-layout-color0
  );
  --jp-search-unselected-match-color: var(--jp-ui-inverse-font-color0);

  /* Icon colors that work well with light or dark backgrounds */
  --jp-icon-contrast-color0: var(--md-purple-600);
  --jp-icon-contrast-color1: var(--md-green-600);
  --jp-icon-contrast-color2: var(--md-pink-600);
  --jp-icon-contrast-color3: var(--md-blue-600);

  /* Button colors */
  --jp-accept-color-normal: var(--md-blue-700);
  --jp-accept-color-hover: var(--md-blue-800);
  --jp-accept-color-active: var(--md-blue-900);
  --jp-warn-color-normal: var(--md-red-700);
  --jp-warn-color-hover: var(--md-red-800);
  --jp-warn-color-active: var(--md-red-900);
  --jp-reject-color-normal: var(--md-grey-600);
  --jp-reject-color-hover: var(--md-grey-700);
  --jp-reject-color-active: var(--md-grey-800);

  /* File or activity icons and switch semantic variables */
  --jp-jupyter-icon-color: #f37626;
  --jp-notebook-icon-color: #f37626;
  --jp-json-icon-color: var(--md-orange-700);
  --jp-console-icon-background-color: var(--md-blue-700);
  --jp-console-icon-color: white;
  --jp-terminal-icon-background-color: var(--md-grey-800);
  --jp-terminal-icon-color: var(--md-grey-200);
  --jp-text-editor-icon-color: var(--md-grey-700);
  --jp-inspector-icon-color: var(--md-grey-700);
  --jp-switch-color: var(--md-grey-400);
  --jp-switch-true-position-color: var(--md-orange-900);
}
</style>
<style type="text/css">
/* Force rendering true colors when outputing to pdf */
* {
  -webkit-print-color-adjust: exact;
}

/* Misc */
a.anchor-link {
  display: none;
}

/* Input area styling */
.jp-InputArea {
  overflow: hidden;
}

.jp-InputArea-editor {
  overflow: hidden;
}

.cm-editor.cm-s-jupyter .highlight pre {
/* weird, but --jp-code-padding defined to be 5px but 4px horizontal padding is hardcoded for pre.cm-line */
  padding: var(--jp-code-padding) 4px;
  margin: 0;

  font-family: inherit;
  font-size: inherit;
  line-height: inherit;
  color: inherit;

}

.jp-OutputArea-output pre {
  line-height: inherit;
  font-family: inherit;
}

.jp-RenderedText pre {
  color: var(--jp-content-font-color1);
  font-size: var(--jp-code-font-size);
}

/* Hiding the collapser by default */
.jp-Collapser {
  display: none;
}

@page {
    margin: 0.5in; /* Margin for each printed piece of paper */
}

@media print {
  .jp-Cell-inputWrapper,
  .jp-Cell-outputWrapper {
    display: block;
  }
}
</style>
<!-- Load mathjax -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.7/latest.js?config=TeX-AMS_CHTML-full,Safe"> </script>
<!-- MathJax configuration -->
<script type="text/x-mathjax-config">
    init_mathjax = function() {
        if (window.MathJax) {
        // MathJax loaded
            MathJax.Hub.Config({
                TeX: {
                    equationNumbers: {
                    autoNumber: "AMS",
                    useLabelIds: true
                    }
                },
                tex2jax: {
                    inlineMath: [ ['$','$'], ["\\(","\\)"] ],
                    displayMath: [ ['$$','$$'], ["\\[","\\]"] ],
                    processEscapes: true,
                    processEnvironments: true
                },
                displayAlign: 'center',
                messageStyle: 'none',
                CommonHTML: {
                    linebreaks: {
                    automatic: true
                    }
                }
            });

            MathJax.Hub.Queue(["Typeset", MathJax.Hub]);
        }
    }
    init_mathjax();
    </script>
<!-- End of mathjax configuration --><script type="module">
  document.addEventListener("DOMContentLoaded", async () => {
    const diagrams = document.querySelectorAll(".jp-Mermaid > pre.mermaid");
    // do not load mermaidjs if not needed
    if (!diagrams.length) {
      return;
    }
    const mermaid = (await import("https://cdnjs.cloudflare.com/ajax/libs/mermaid/11.10.0/mermaid.esm.min.mjs")).default;
    const elkUrl = "https://cdnjs.cloudflare.com/ajax/libs/mermaid-layout-elk/0.1.9/mermaid-layout-elk.esm.min.mjs";
    if(elkUrl) {
      const elkLayouts = (await import(elkUrl)).default;
      mermaid.registerLayoutLoaders(elkLayouts);
    }
    const parser = new DOMParser();

    mermaid.initialize({
      maxTextSize: 100000,
      maxEdges: 100000,
      startOnLoad: false,
      fontFamily: window
        .getComputedStyle(document.body)
        .getPropertyValue("--jp-ui-font-family"),
      theme: document.querySelector("body[data-jp-theme-light='true']")
        ? "default"
        : "dark",
    });

    let _nextMermaidId = 0;

    function makeMermaidImage(svg) {
      const img = document.createElement("img");
      const doc = parser.parseFromString(svg, "image/svg+xml");
      const svgEl = doc.querySelector("svg");
      const { maxWidth } = svgEl?.style || {};
      const firstTitle = doc.querySelector("title");
      const firstDesc = doc.querySelector("desc");

      img.setAttribute("src", `data:image/svg+xml,${encodeURIComponent(svg)}`);
      if (maxWidth) {
        img.width = parseInt(maxWidth);
      }
      if (firstTitle) {
        img.setAttribute("alt", firstTitle.textContent);
      }
      if (firstDesc) {
        const caption = document.createElement("figcaption");
        caption.className = "sr-only";
        caption.textContent = firstDesc.textContent;
        return [img, caption];
      }
      return [img];
    }

    async function makeMermaidError(text) {
      let errorMessage = "";
      try {
        await mermaid.parse(text);
      } catch (err) {
        errorMessage = `${err}`;
      }

      const result = document.createElement("details");
      result.className = 'jp-RenderedMermaid-Details';
      const summary = document.createElement("summary");
      summary.className = 'jp-RenderedMermaid-Summary';
      const pre = document.createElement("pre");
      const code = document.createElement("code");
      code.innerText = text;
      pre.appendChild(code);
      summary.appendChild(pre);
      result.appendChild(summary);

      const warning = document.createElement("pre");
      warning.innerText = errorMessage;
      result.appendChild(warning);
      return [result];
    }

    async function renderOneMarmaid(src) {
      const id = `jp-mermaid-${_nextMermaidId++}`;
      const parent = src.parentNode;
      let raw = src.textContent.trim();
      const el = document.createElement("div");
      el.style.visibility = "hidden";
      document.body.appendChild(el);
      let results = null;
      let output = null;
      try {
        let { svg } = await mermaid.render(id, raw, el);
        svg = cleanMermaidSvg(svg);
        results = makeMermaidImage(svg);
        output = document.createElement("figure");
        results.map(output.appendChild, output);
      } catch (err) {
        parent.classList.add("jp-mod-warning");
        results = await makeMermaidError(raw);
        output = results[0];
      } finally {
        el.remove();
      }
      parent.classList.add("jp-RenderedMermaid");
      parent.appendChild(output);
    }


    /**
     * Post-process to ensure mermaid diagrams contain only valid SVG and XHTML.
     */
    function cleanMermaidSvg(svg) {
      svg = svg.replace(RE_VOID_ELEMENT, replaceVoidElement);
      return `${SVG_XML_HEADER}${svg}`;
    }


    /**
     * A regular expression for all void elements, which may include attributes and
     * a slash.
     *
     * @see https://developer.mozilla.org/en-US/docs/Glossary/Void_element
     *
     * Of these, only `<br>` is generated by Mermaid in place of `\n`,
     * but _any_ "malformed" tag will break the SVG rendering entirely.
     */
    const RE_VOID_ELEMENT =
      /<\s*(area|base|br|col|embed|hr|img|input|link|meta|param|source|track|wbr)\s*([^>]*?)\s*>/gi;

    /**
     * Ensure a void element is closed with a slash, preserving any attributes.
     */
    function replaceVoidElement(match, tag, rest) {
      rest = rest.trim();
      if (!rest.endsWith('/')) {
        rest = `${rest} /`;
      }
      return `<${tag} ${rest}>`;
    }


  /**
   * Named HTML entities with their decimal equivalent codes.
   *
   * @see https://www.w3.org/TR/WD-html40-970708/sgml/entities.html
   * */
  const HTML_ENTITIES = `<!ENTITY Aacute "&#193;">
<!ENTITY aacute "&#225;">
<!ENTITY Acirc "&#194;">
<!ENTITY acirc "&#226;">
<!ENTITY acute "&#180;">
<!ENTITY AElig "&#198;">
<!ENTITY aelig "&#230;">
<!ENTITY Agrave "&#192;">
<!ENTITY agrave "&#224;">
<!ENTITY alefsym "&#8501;">
<!ENTITY Alpha "&#913;">
<!ENTITY alpha "&#945;">
<!ENTITY amp "&#38;">
<!ENTITY and "&#8869;">
<!ENTITY ang "&#8736;">
<!ENTITY Aring "&#197;">
<!ENTITY aring "&#229;">
<!ENTITY asymp "&#8776;">
<!ENTITY Atilde "&#195;">
<!ENTITY atilde "&#227;">
<!ENTITY Auml "&#196;">
<!ENTITY auml "&#228;">
<!ENTITY bdquo "&#8222;">
<!ENTITY Beta "&#914;">
<!ENTITY beta "&#946;">
<!ENTITY brvbar "&#166;">
<!ENTITY bull "&#8226;">
<!ENTITY cap "&#8745;">
<!ENTITY Ccedil "&#199;">
<!ENTITY ccedil "&#231;">
<!ENTITY cedil "&#184;">
<!ENTITY cent "&#162;">
<!ENTITY Chi "&#935;">
<!ENTITY chi "&#967;">
<!ENTITY circ "&#710;">
<!ENTITY clubs "&#9827;">
<!ENTITY cong "&#8773;">
<!ENTITY copy "&#169;">
<!ENTITY crarr "&#8629;">
<!ENTITY cup "&#8746;">
<!ENTITY curren "&#164;">
<!ENTITY dagger "&#8224;">
<!ENTITY Dagger "&#8225;">
<!ENTITY darr "&#8595;">
<!ENTITY dArr "&#8659;">
<!ENTITY deg "&#176;">
<!ENTITY Delta "&#916;">
<!ENTITY delta "&#948;">
<!ENTITY diams "&#9830;">
<!ENTITY divide "&#247;">
<!ENTITY Eacute "&#201;">
<!ENTITY eacute "&#233;">
<!ENTITY Ecirc "&#202;">
<!ENTITY ecirc "&#234;">
<!ENTITY Egrave "&#200;">
<!ENTITY egrave "&#232;">
<!ENTITY empty "&#8709;">
<!ENTITY emsp "&#8195;">
<!ENTITY ensp "&#8194;">
<!ENTITY epsilon "&#949;">
<!ENTITY Epsilon "&#917;">
<!ENTITY equiv "&#8801;">
<!ENTITY Eta "&#919;">
<!ENTITY eta "&#951;">
<!ENTITY ETH "&#208;">
<!ENTITY eth "&#240;">
<!ENTITY Euml "&#203;">
<!ENTITY euml "&#235;">
<!ENTITY exist "&#8707;">
<!ENTITY fnof "&#402;">
<!ENTITY forall "&#8704;">
<!ENTITY frac12 "&#189;">
<!ENTITY frac14 "&#188;">
<!ENTITY frac34 "&#190;">
<!ENTITY frasl "&#8260;">
<!ENTITY Gamma "&#915;">
<!ENTITY gamma "&#947;">
<!ENTITY ge "&#8805;">
<!ENTITY gt "&#62;">
<!ENTITY harr "&#8596;">
<!ENTITY hArr "&#8660;">
<!ENTITY hearts "&#9829;">
<!ENTITY hellip "&#8230;">
<!ENTITY Iacute "&#205;">
<!ENTITY iacute "&#237;">
<!ENTITY Icirc "&#206;">
<!ENTITY icirc "&#238;">
<!ENTITY iexcl "&#161;">
<!ENTITY Igrave "&#204;">
<!ENTITY igrave "&#236;">
<!ENTITY image "&#8465;">
<!ENTITY infin "&#8734;">
<!ENTITY int "&#8747;">
<!ENTITY Iota "&#921;">
<!ENTITY iota "&#953;">
<!ENTITY iquest "&#191;">
<!ENTITY isin "&#8712;">
<!ENTITY Iuml "&#207;">
<!ENTITY iuml "&#239;">
<!ENTITY Kappa "&#922;">
<!ENTITY kappa "&#954;">
<!ENTITY Lambda "&#923;">
<!ENTITY lambda "&#955;">
<!ENTITY lang "&#9001;">
<!ENTITY laquo "&#171;">
<!ENTITY larr "&#8592;">
<!ENTITY lArr "&#8656;">
<!ENTITY lceil "&#8968;">
<!ENTITY ldquo "&#8220;">
<!ENTITY le "&#8804;">
<!ENTITY lfloor "&#8970;">
<!ENTITY lowast "&#8727;">
<!ENTITY loz "&#9674;">
<!ENTITY lrm "&#8206;">
<!ENTITY lsaquo "&#8249;">
<!ENTITY lsquo "&#8216;">
<!ENTITY lt "&#60;">
<!ENTITY macr "&#175;">
<!ENTITY mdash "&#8212;">
<!ENTITY micro "&#181;">
<!ENTITY middot "&#183;">
<!ENTITY minus "&#8722;">
<!ENTITY Mu "&#924;">
<!ENTITY mu "&#956;">
<!ENTITY nabla "&#8711;">
<!ENTITY nbsp "&#160;">
<!ENTITY ndash "&#8211;">
<!ENTITY ne "&#8800;">
<!ENTITY ni "&#8715;">
<!ENTITY not "&#172;">
<!ENTITY notin "&#8713;">
<!ENTITY nsub "&#8836;">
<!ENTITY Ntilde "&#209;">
<!ENTITY ntilde "&#241;">
<!ENTITY Nu "&#925;">
<!ENTITY nu "&#957;">
<!ENTITY Oacute "&#211;">
<!ENTITY oacute "&#243;">
<!ENTITY Ocirc "&#212;">
<!ENTITY ocirc "&#244;">
<!ENTITY OElig "&#338;">
<!ENTITY oelig "&#339;">
<!ENTITY Ograve "&#210;">
<!ENTITY ograve "&#242;">
<!ENTITY oline "&#8254;">
<!ENTITY Omega "&#937;">
<!ENTITY omega "&#969;">
<!ENTITY Omicron "&#927;">
<!ENTITY omicron "&#959;">
<!ENTITY oplus "&#8853;">
<!ENTITY or "&#8870;">
<!ENTITY ordf "&#170;">
<!ENTITY ordm "&#186;">
<!ENTITY Oslash "&#216;">
<!ENTITY oslash "&#248;">
<!ENTITY Otilde "&#213;">
<!ENTITY otilde "&#245;">
<!ENTITY otimes "&#8855;">
<!ENTITY Ouml "&#214;">
<!ENTITY ouml "&#246;">
<!ENTITY para "&#182;">
<!ENTITY part "&#8706;">
<!ENTITY permil "&#8240;">
<!ENTITY perp "&#8869;">
<!ENTITY Phi "&#934;">
<!ENTITY phi "&#966;">
<!ENTITY Pi "&#928;">
<!ENTITY pi "&#960;">
<!ENTITY piv "&#982;">
<!ENTITY plusmn "&#177;">
<!ENTITY pound "&#163;">
<!ENTITY prime "&#8242;">
<!ENTITY Prime "&#8243;">
<!ENTITY prod "&#8719;">
<!ENTITY prop "&#8733;">
<!ENTITY Psi "&#936;">
<!ENTITY psi "&#968;">
<!ENTITY quot "&#34;">
<!ENTITY radic "&#8730;">
<!ENTITY rang "&#9002;">
<!ENTITY raquo "&#187;">
<!ENTITY rarr "&#8594;">
<!ENTITY rArr "&#8658;">
<!ENTITY rceil "&#8969;">
<!ENTITY rdquo "&#8221;">
<!ENTITY real "&#8476;">
<!ENTITY reg "&#174;">
<!ENTITY rfloor "&#8971;">
<!ENTITY Rho "&#929;">
<!ENTITY rho "&#961;">
<!ENTITY rlm "&#8207;">
<!ENTITY rsaquo "&#8250;">
<!ENTITY rsquo "&#8217;">
<!ENTITY sbquo "&#8218;">
<!ENTITY Scaron "&#352;">
<!ENTITY scaron "&#353;">
<!ENTITY sdot "&#8901;">
<!ENTITY sect "&#167;">
<!ENTITY shy "&#173;">
<!ENTITY Sigma "&#931;">
<!ENTITY sigma "&#963;">
<!ENTITY sigmaf "&#962;">
<!ENTITY sim "&#8764;">
<!ENTITY spades "&#9824;">
<!ENTITY sub "&#8834;">
<!ENTITY sube "&#8838;">
<!ENTITY sum "&#8721;">
<!ENTITY sup "&#8835;">
<!ENTITY sup1 "&#185;">
<!ENTITY sup2 "&#178;">
<!ENTITY sup3 "&#179;">
<!ENTITY supe "&#8839;">
<!ENTITY szlig "&#223;">
<!ENTITY Tau "&#932;">
<!ENTITY tau "&#964;">
<!ENTITY there4 "&#8756;">
<!ENTITY Theta "&#920;">
<!ENTITY theta "&#952;">
<!ENTITY thetasym "&#977;">
<!ENTITY thinsp "&#8201;">
<!ENTITY THORN "&#222;">
<!ENTITY thorn "&#254;">
<!ENTITY tilde "&#732;">
<!ENTITY times "&#215;">
<!ENTITY trade "&#8482;">
<!ENTITY Uacute "&#218;">
<!ENTITY uacute "&#250;">
<!ENTITY uarr "&#8593;">
<!ENTITY uArr "&#8657;">
<!ENTITY Ucirc "&#219;">
<!ENTITY ucirc "&#251;">
<!ENTITY Ugrave "&#217;">
<!ENTITY ugrave "&#249;">
<!ENTITY uml "&#168;">
<!ENTITY upsih "&#978;">
<!ENTITY Upsilon "&#933;">
<!ENTITY upsilon "&#965;">
<!ENTITY Uuml "&#220;">
<!ENTITY uuml "&#252;">
<!ENTITY weierp "&#8472;">
<!ENTITY Xi "&#926;">
<!ENTITY xi "&#958;">
<!ENTITY Yacute "&#221;">
<!ENTITY yacute "&#253;">
<!ENTITY yen "&#165;">
<!ENTITY Yuml "&#376;">
<!ENTITY yuml "&#255;">
<!ENTITY Zeta "&#918;">
<!ENTITY zeta "&#950;">
<!ENTITY zwj "&#8205;">
<!ENTITY zwnj "&#8204;">`.replace(/\n/g, ' ');

  /**
   * A reasonably strict xml declaration.
   */
  const XML_DECL = '<?xml version="1.0" standalone="no"?>';

  /**
   * The beginning of the XML doctype declaration.
   */
  const DOCTYPE_START = `<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd" [`;

  /**
   * The end of the XML docype declaration.
   */
  const DOCTYPE_END = ']>';

  /**
   * A full header for an SVG XML document.
   */
  const SVG_XML_HEADER = `${XML_DECL}
    ${DOCTYPE_START}${HTML_ENTITIES}${DOCTYPE_END}`;

    void Promise.all([...diagrams].map(renderOneMarmaid));
  });
</script>
<style>
  .jp-Mermaid:not(.jp-RenderedMermaid) {
    display: none;
  }

  .jp-RenderedMermaid {
    overflow: auto;
    display: flex;
  }

  .jp-RenderedMermaid.jp-mod-warning {
    width: auto;
    padding: 0.5em;
    margin-top: 0.5em;
    border: var(--jp-border-width) solid var(--jp-warn-color2);
    border-radius: var(--jp-border-radius);
    color: var(--jp-ui-font-color1);
    font-size: var(--jp-ui-font-size1);
    white-space: pre-wrap;
    word-wrap: break-word;
  }

  .jp-RenderedMermaid figure {
    margin: 0;
    overflow: auto;
    max-width: 100%;
  }

  .jp-RenderedMermaid img {
    max-width: 100%;
  }

  .jp-RenderedMermaid-Details > pre {
    margin-top: 1em;
  }

  .jp-RenderedMermaid-Summary {
    color: var(--jp-warn-color2);
  }

  .jp-RenderedMermaid:not(.jp-mod-warning) pre {
    display: none;
  }

  .jp-RenderedMermaid-Summary > pre {
    display: inline-block;
    white-space: normal;
  }
</style>
<!-- End of mermaid configuration --></head>
<body class="jp-Notebook" data-jp-theme-light="true" data-jp-theme-name="JupyterLab Light">
<main>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<h2 id="Assignment-2-KMeans-Clustering">Assignment 2 KMeans Clustering<a class="anchor-link" href="#Assignment-2-KMeans-Clustering">¶</a></h2>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>The Wine data set consists of 13 different parameters of wine such as Alcohol, Malic, Ash, Alcalinity, Magnesium, Phenols, Flavanoids, Nonflavanoids, Proanthocyanins, Color, Hue, Dilution, and Proline content which was measured for 176 wine samples. These wines were grown in the same region in Italy but derived from different cultivars. In this project you're going to cluster the wines based on Phenols and Flavanoids.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 1: Import the librarys (pandas, matplotlib, and seaborn) and read the Wine csv file into df dataframe and display first 5 rows of it</strong></p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [32]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="kn">import</span><span class="w"> </span><span class="nn">pandas</span><span class="w"> </span><span class="k">as</span><span class="w"> </span><span class="nn">pd</span>
<span class="kn">import</span><span class="w"> </span><span class="nn">matplotlib.pyplot</span><span class="w"> </span><span class="k">as</span><span class="w"> </span><span class="nn">plt</span>
<span class="kn">import</span><span class="w"> </span><span class="nn">seaborn</span><span class="w"> </span><span class="k">as</span><span class="w"> </span><span class="nn">sns</span>
<span class="n">df</span><span class="o">=</span><span class="n">pd</span><span class="o">.</span><span class="n">read_csv</span><span class="p">(</span><span class="s1">'wine.csv'</span><span class="p">)</span>
<span class="n">df</span><span class="o">.</span><span class="n">head</span><span class="p">(</span><span class="mi">5</span><span class="p">)</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child jp-OutputArea-executeResult">
<div class="jp-OutputPrompt jp-OutputArea-prompt">Out[32]:</div>
<div class="jp-RenderedHTMLCommon jp-RenderedHTML jp-OutputArea-output jp-OutputArea-executeResult" data-mime-type="text/html" tabindex="0">
<div>
<style scoped="">
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
<thead>
<tr style="text-align: right;">
<th></th>
<th>Alcohol</th>
<th>Malic_Acid</th>
<th>Ash</th>
<th>Ash_Alcanity</th>
<th>Magnesium</th>
<th>Phenols</th>
<th>Flavanoids</th>
<th>Nonflavanoid_Phenols</th>
<th>Proanthocyanins</th>
<th>Color_Intensity</th>
<th>Hue</th>
<th>OD280</th>
<th>Proline</th>
</tr>
</thead>
<tbody>
<tr>
<th>0</th>
<td>12.37</td>
<td>1.07</td>
<td>2.10</td>
<td>18.5</td>
<td>88</td>
<td>3.52</td>
<td>3.75</td>
<td>0.24</td>
<td>1.95</td>
<td>4.50</td>
<td>1.04</td>
<td>2.77</td>
<td>660</td>
</tr>
<tr>
<th>1</th>
<td>13.82</td>
<td>1.75</td>
<td>2.42</td>
<td>14.0</td>
<td>111</td>
<td>3.88</td>
<td>3.74</td>
<td>0.32</td>
<td>1.87</td>
<td>7.05</td>
<td>1.01</td>
<td>3.26</td>
<td>1190</td>
</tr>
<tr>
<th>2</th>
<td>14.75</td>
<td>1.73</td>
<td>2.39</td>
<td>11.4</td>
<td>91</td>
<td>3.10</td>
<td>3.69</td>
<td>0.43</td>
<td>2.81</td>
<td>5.40</td>
<td>1.25</td>
<td>2.73</td>
<td>1150</td>
</tr>
<tr>
<th>3</th>
<td>13.72</td>
<td>1.43</td>
<td>2.50</td>
<td>16.7</td>
<td>108</td>
<td>3.40</td>
<td>3.67</td>
<td>0.19</td>
<td>2.04</td>
<td>6.80</td>
<td>0.89</td>
<td>2.87</td>
<td>1285</td>
</tr>
<tr>
<th>4</th>
<td>14.38</td>
<td>1.87</td>
<td>2.38</td>
<td>12.0</td>
<td>102</td>
<td>3.30</td>
<td>3.64</td>
<td>0.29</td>
<td>2.96</td>
<td>7.50</td>
<td>1.20</td>
<td>3.00</td>
<td>1547</td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 2: Exploratory data analysis.</strong></p>
<p>a. check the shape of dataset</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [33]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">df</span><span class="o">.</span><span class="n">shape</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child jp-OutputArea-executeResult">
<div class="jp-OutputPrompt jp-OutputArea-prompt">Out[33]:</div>
<div class="jp-RenderedText jp-OutputArea-output jp-OutputArea-executeResult" data-mime-type="text/plain" tabindex="0">
<pre>(176, 13)</pre>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>b. View the statistical summary of numerical variables (describe)</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [34]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">df</span><span class="o">.</span><span class="n">describe</span><span class="p">()</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child jp-OutputArea-executeResult">
<div class="jp-OutputPrompt jp-OutputArea-prompt">Out[34]:</div>
<div class="jp-RenderedHTMLCommon jp-RenderedHTML jp-OutputArea-output jp-OutputArea-executeResult" data-mime-type="text/html" tabindex="0">
<div>
<style scoped="">
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
<thead>
<tr style="text-align: right;">
<th></th>
<th>Alcohol</th>
<th>Malic_Acid</th>
<th>Ash</th>
<th>Ash_Alcanity</th>
<th>Magnesium</th>
<th>Phenols</th>
<th>Flavanoids</th>
<th>Nonflavanoid_Phenols</th>
<th>Proanthocyanins</th>
<th>Color_Intensity</th>
<th>Hue</th>
<th>OD280</th>
<th>Proline</th>
</tr>
</thead>
<tbody>
<tr>
<th>count</th>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
<td>176.000000</td>
</tr>
<tr>
<th>mean</th>
<td>13.002045</td>
<td>2.342216</td>
<td>2.360966</td>
<td>19.460795</td>
<td>99.585227</td>
<td>2.284375</td>
<td>2.001136</td>
<td>0.361477</td>
<td>1.587784</td>
<td>5.032045</td>
<td>0.956057</td>
<td>2.604375</td>
<td>743.193182</td>
</tr>
<tr>
<th>std</th>
<td>0.804145</td>
<td>1.121870</td>
<td>0.267880</td>
<td>3.280905</td>
<td>14.275398</td>
<td>0.621132</td>
<td>0.966694</td>
<td>0.124855</td>
<td>0.574865</td>
<td>2.313942</td>
<td>0.228935</td>
<td>0.709155</td>
<td>307.988380</td>
</tr>
<tr>
<th>min</th>
<td>11.030000</td>
<td>0.740000</td>
<td>1.360000</td>
<td>10.600000</td>
<td>70.000000</td>
<td>0.980000</td>
<td>0.340000</td>
<td>0.130000</td>
<td>0.410000</td>
<td>1.280000</td>
<td>0.480000</td>
<td>1.270000</td>
<td>278.000000</td>
</tr>
<tr>
<th>25%</th>
<td>12.367500</td>
<td>1.607500</td>
<td>2.210000</td>
<td>17.200000</td>
<td>88.000000</td>
<td>1.735000</td>
<td>1.175000</td>
<td>0.267500</td>
<td>1.247500</td>
<td>3.200000</td>
<td>0.780000</td>
<td>1.927500</td>
<td>501.500000</td>
</tr>
<tr>
<th>50%</th>
<td>13.050000</td>
<td>1.865000</td>
<td>2.360000</td>
<td>19.500000</td>
<td>98.000000</td>
<td>2.335000</td>
<td>2.120000</td>
<td>0.340000</td>
<td>1.545000</td>
<td>4.640000</td>
<td>0.965000</td>
<td>2.780000</td>
<td>673.500000</td>
</tr>
<tr>
<th>75%</th>
<td>13.672500</td>
<td>3.105000</td>
<td>2.552500</td>
<td>21.500000</td>
<td>107.000000</td>
<td>2.800000</td>
<td>2.807500</td>
<td>0.432500</td>
<td>1.952500</td>
<td>6.200000</td>
<td>1.120000</td>
<td>3.170000</td>
<td>985.000000</td>
</tr>
<tr>
<th>max</th>
<td>14.830000</td>
<td>5.800000</td>
<td>3.220000</td>
<td>30.000000</td>
<td>162.000000</td>
<td>3.880000</td>
<td>3.750000</td>
<td>0.660000</td>
<td>3.580000</td>
<td>13.000000</td>
<td>1.710000</td>
<td>4.000000</td>
<td>1547.000000</td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>c. check for null values</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [35]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">df</span><span class="o">.</span><span class="n">isnull</span><span class="p">()</span><span class="o">.</span><span class="n">sum</span><span class="p">()</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child jp-OutputArea-executeResult">
<div class="jp-OutputPrompt jp-OutputArea-prompt">Out[35]:</div>
<div class="jp-RenderedText jp-OutputArea-output jp-OutputArea-executeResult" data-mime-type="text/plain" tabindex="0">
<pre>Alcohol                 0
Malic_Acid              0
Ash                     0
Ash_Alcanity            0
Magnesium               0
Phenols                 0
Flavanoids              0
Nonflavanoid_Phenols    0
Proanthocyanins         0
Color_Intensity         0
Hue                     0
OD280                   0
Proline                 0
dtype: int64</pre>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>d. drop duplicates</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [36]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">df</span><span class="o">.</span><span class="n">drop_duplicates</span><span class="p">(</span><span class="n">inplace</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
</pre></div>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>e. Create histplot with 'kernel density estimate' for Phenols</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [37]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">sns</span><span class="o">.</span><span class="n">histplot</span><span class="p">(</span><span class="n">df</span><span class="p">[</span><span class="s1">'Phenols'</span><span class="p">],</span> <span class="n">kde</span><span class="o">=</span><span class="kc">True</span><span class="p">,</span><span class="n">edgecolor</span><span class="o">=</span><span class="s1">'white'</span><span class="p">,</span><span class="n">bins</span><span class="o">=</span><span class="mi">30</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">title</span><span class="p">(</span><span class="s1">'Count of Phenols'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">xlabel</span><span class="p">(</span><span class="s1">'Phenols'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">ylabel</span><span class="p">(</span><span class="s1">'Count'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">show</span><span class="p">()</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child">
<div class="jp-OutputPrompt jp-OutputArea-prompt"></div>
<div class="jp-RenderedImage jp-OutputArea-output" tabindex="0">
<img alt="No description has been provided for this image" class="" src="data:image/png;base64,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oGXEx93dHefPnwcArF+/HiqVCk1NTfjhhx/www8/4PTp0wgMDMTevXtbPc+1HmfLli1wdHTE448/bl5//vz5qKysxJ49e9rM7eDggNraWuTm5pqXTZs27ab3BxF1P47oEFGXSUlJQUNDA5ycnDB16lT85S9/gY+PD2pqagAAnp6erdZXq9VoamoCAOTk5ABoKTx/FBcXh8DAwFbLrvU4ubm5CA8PN4/MAICTkxP8/f1bFZk/euihh3D48GH07dsX0dHRmDBhAp555hlERER0bAcQkehYdIioy/zxYOSOcnV1hUqlwtq1a28qg7e3N6qqqq5YXl1dDW9v7za3sbe3x5dffolly5bh8OHDWL58OQYPHozMzEx4eXndVB4i6l786oqILNKkSZNQXFyMn376qdXyxsbGDk00OHLkSGRnZ+PUqVPmZVu3boVer8ewYcPa3KawsBBAy1dYY8eOxfLly1FTU2P+OoyIrAdHdIjIIsXHx+PVV1/FrFmz8OyzzyI2NhYXL17Ehg0b8MMPP8DDw6NdjzN06FA88MADuOOOO/Dyyy9Dp9Phgw8+wIsvvojIyMg2t1mzZg02bdqEqVOnwsfHB+vXr0ePHj0wcODATnyFRNQdOKJDRF3innvuMc+E/GcqlQqzZs264tiaadOmtZqv5oMPPsC2bdtgNBqRlJQENzc37N27F/379+/Q46xcuRLvv/8+zp49i6ysLHzxxRf44IMPzPfL5XLMmjULvr6+AICXX34Z//znP1FZWYkDBw5g/PjxOHLkCBwdHW9mlxCRCHgJCCIiIpIsjugQERGRZLHoEBERkWSx6BAREZFksegQERGRZLHoEBERkWSx6BAREZFksegQERGRZLHoEBERkWSx6BAREZFksegQERGRZLHoEBERkWSx6BAREZFk/X9bM+z4q88HUgAAAABJRU5ErkJggg=="/>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>f. Create histgram for Flavanoids</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [38]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">sns</span><span class="o">.</span><span class="n">histplot</span><span class="p">(</span><span class="n">df</span><span class="p">[</span><span class="s1">'Flavanoids'</span><span class="p">],</span><span class="n">bins</span><span class="o">=</span><span class="mi">30</span><span class="p">,</span><span class="n">edgecolor</span><span class="o">=</span><span class="s1">'white'</span><span class="p">,</span><span class="n">kde</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">title</span><span class="p">(</span><span class="s1">'Count of Flavanoids'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">xlabel</span><span class="p">(</span><span class="s1">'Flavanoids'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">ylabel</span><span class="p">(</span><span class="s1">'Count'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">show</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child jp-OutputArea-executeResult">
<div class="jp-OutputPrompt jp-OutputArea-prompt">Out[38]:</div>
<div class="jp-RenderedText jp-OutputArea-output jp-OutputArea-executeResult" data-mime-type="text/plain" tabindex="0">
<pre>&lt;function matplotlib.pyplot.show(close=None, block=None)&gt;</pre>
</div>
</div>
<div class="jp-OutputArea-child">
<div class="jp-OutputPrompt jp-OutputArea-prompt"></div>
<div class="jp-RenderedImage jp-OutputArea-output" tabindex="0">
<img alt="No description has been provided for this image" class="" src="data:image/png;base64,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Y5ghIiIiSWOYISIiIkljmCEiaiUsgiBK34aQYs3U/JRiF0BERM1DLpNhZ1wWtAZTvfp5ONlhTFf/JqqqdlKsmZofwwwRUSuiNZiQqzeKXUa9SLFmal48zURERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREkqYU880FQcDu3buxYcMGBAQE4L333rtlm3Xr1mH//v2wt7fHY489hiFDhohQLREREdki0Y7MVFRUICIiAh999BGSk5Oxe/fuW7abPn065s6di44dO8LNzQ2jRo3CN99807zFEhERkc0S7ciMQqHAnj17EBYWhtmzZ+Po0aM12ly8eBFffPEF9u3bhxEjRgAA7Ozs8Pe//x2TJ0+GnZ1dc5dNRERENka0IzNyuRxhYWG1ttmxYwc8PT0xbNgw67LHH38cBQUFiImJaeoSiYiISAJsegDwtWvX0KZNG8jlv5cZGhoKALh+/fot+xiNRuh0umoPIiIiarlsOsyUl5fD2dm52jJ7e3soFAqUl5ffss+iRYug0Wisj6CgoOYo9a5YBEHsEugOGvId8fu1ffx+iVoGUa9muhONRgOtVlttWVFREcxmM9zc3G7ZZ/78+Zg7d671uU6ns9lAI5fJsDMuC1qDqV79Qj0dER3h3URV0R/d7Xfk4WSHMV39m6gqaiz8folaBpsOM926dcOXX34Jg8EAJycnAEBcXBwAoGvXrrfso1aroVarm63GhtIaTMjVG+vVx92RA5+b0918RyQd/H6JpM+mTzONGzcOSqUSK1asAFA158ySJUsQFRWFzp07i1wdERER2QJRj8y8/PLLSEtLQ2xsLPLy8vDEE08AAFatWgW1Wg1vb2989dVXmDp1KrZu3YqioiJotVrs3LlTzLKJiIjIhogaZkaMGIGioiKMHz++2nKFQmH9/4kTJ2Lo0KGIiYmBWq3GoEGD4ODg0MyVEhERka0SNczcd999dWrn7e2NBx98sImrISIiIimy6TEzRERERHfCMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSxjBDREREksYwQ0RERJLGMENERESSpqxvh9OnT8NgMGDIkCH1eq0hEhIScOnSJdjZ2aFnz54IDAxs1PUTERGRdNX7yMyhQ4ewffv22772008/NbiomywWC6ZMmYJ77rkHa9euxfLly9GuXTu8//77jfYeREREJG31PjJTm2vXriEkJKTR1nfw4EGsXbsWZ8+eRY8ePQAAn376KWbOnInnn38eLi4ujfZeREREJE11DjMrV67EokWLUFRUBLPZjC1btlR73WAwoKCgAKdOnWq04sxmMwAgICDAuiwwMBByuRyVlZWN9j5EREQkXXUOM71798bf//537Nu3D8XFxXj00Uerve7q6ooBAwYgNDS00YobNWoUnn32WYwfPx5TpkyBwWDA119/jWXLlsHd3f2WfYxGI4xGo/W5TqdrtHqIiIjI9tQ5zHTv3h3du3fH8OHDYTQa0bVr16asCwAgk8nQoUMH7Nu3D/v374fBYIBMJkNwcPBt+yxatAhvv/12k9dGRCQGiyBALpOJXUa9SLFmkpZ6j5lp3759U9RxS99//z0WLFiAc+fOoWPHjgCANWvW4JFHHkFiYiLatm1bo8/8+fMxd+5c63OdToegoKBmq5mIqCnJZTLsjMuC1mCqV79QT0dER3g3UVW1k2LNJC13NQB41apV+M9//oPk5GSYTNV3znnz5mHx4sWNUtyvv/6K9u3bW4MMAIwfPx5PPvkkTpw4ccswo1aroVarG+X9iYhskdZgQq7eeOeGf+DuaNdE1dSNFGsm6ah3mImNjcVzzz2HBQsWoGfPnlCpVNVev1XAuFvBwcFIS0uDTqeDq6srAODChQvW14iIiIjqHWZOnDiBiRMn4s0332yKeqqZNm0aPv30UwwdOhRPP/00DAYDli9fjjFjxqB///5N/v5ERERk++odZvz9/SGXN89dENzc3BAXF4fVq1cjISEBdnZ2WLp0KSZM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"/>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>g. Create a scatter plot to show Phenols vs. Flavanoids</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [39]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">plt</span><span class="o">.</span><span class="n">title</span><span class="p">(</span><span class="s1">'Phenols vs. Flavanoids'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">xlabel</span><span class="p">(</span><span class="s1">'Flavanoids'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">ylabel</span><span class="p">(</span><span class="s1">'Phenols'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">scatter</span><span class="p">(</span><span class="n">df</span><span class="p">[</span><span class="s1">'Flavanoids'</span><span class="p">],</span><span class="n">df</span><span class="p">[</span><span class="s1">'Phenols'</span><span class="p">])</span>
<span class="n">plt</span><span class="o">.</span><span class="n">show</span><span class="p">()</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child">
<div class="jp-OutputPrompt jp-OutputArea-prompt"></div>
<div class="jp-RenderedImage jp-OutputArea-output" tabindex="0">
<img alt="No description has been provided for this image" class="" src="data:image/png;base64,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N0RERGQoTG6IiIjIUJjcEBERkaEwuSEiIiJDYXJDREREhqKZ5OaNN95AVFQUpkyZ4nbfzz77DB06dEBcXBwGDBiAPXv2+CFCIiIi0gNNzHOzefNmfP7554iJiUFJSYnLfZcuXYoJEybg008/Rffu3fHOO++gb9++yMzMRHx8vKTXs1gsyM3NRf369WssFEdERETaJITAxYsX0aRJEwQEuGifESo7d+6cSExMFJs3bxYdOnQQkyZNcrl/+/btxRNPPGH7vry8XDRu3FhMmzZN8mvm5OQIAPziF7/4xS9+8UuHXzk5OS6f86q33IwdOxajR49Gr1693O574cIF7Nu3D9OmTbNtCwwMRN++fbFlyxbJr1m/fn0AQE5ODiIiIjwPmoiIiPyuqKgICQkJtue4M6omNx988AFyc3OxfPlySfvn5uYCQI2VdBs1aoT09HSnx5WVldkt6Hbx4kUAQEREBJMbIiIinXFXUqJaQfEff/yBGTNmYPHixQ7XZnGlej9bUFAQhItVJGbOnInIyEjbl6cLCxIREZF+qJbcbNq0CWazGTfddBOioqIQFRWFffv24aOPPkJUVBQqKipqHNOoUSMAwNmzZ+22FxQU2H7myJQpU2A2m21fOTk58l4MERERaYZqyc348eNx5swZZGVl2b6Sk5MxduxYZGVlITAwsMYxsbGxaNWqFTZv3my3fdOmTejatavT1woNDbV1QbErioiIyNhUS25CQkJsLTbWr8DAQISGhiIqKsq239/+9jf06NHD9v2kSZOwYMECbN26FVeuXMHMmTORn5+PJ554QoWrICIiIq1RfbSUO5cvX0ZRUZHt+2eeeQZnz57FoEGDUFxcjMTERHz99ddo06aNilESERGRVpiEq0pcP7t48SKCgoJQp04d27aSkhKUl5fXGPYlhEBpaandvlIVFRUhMjISZrOZXVREREQ6IfX5ramWG0fj1p0lLyaTyavEhoiIiIxNM2tLEREREcmByQ0REREZiqa6pYiIiEifKiwCO48XouBiKRrVD0OXltEIDFBncWomN0REROSTdRl5mLEmE3nmUtu2+MgwTB+ajIEp8X6Ph91SRERE5LV1GXmYsCjdLrEBgHxzKSYsSse6jDy/x8TkhoiISOcqLAJpR89h9d5TSDt6DhUW/8zyUmERmLEmE45ezbptxppMv8VjxW4pIiIiHVOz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"/>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>h. When you look at this scatter plot, how many clusters do you think there should be?</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>2 clusters</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 3: Import required Libraries for K-Means clustering</strong></p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [40]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="kn">from</span><span class="w"> </span><span class="nn">sklearn.preprocessing</span><span class="w"> </span><span class="kn">import</span> <span class="n">StandardScaler</span>
<span class="kn">from</span><span class="w"> </span><span class="nn">sklearn.cluster</span><span class="w"> </span><span class="kn">import</span> <span class="n">KMeans</span>
<span class="kn">from</span><span class="w"> </span><span class="nn">sklearn.metrics</span><span class="w"> </span><span class="kn">import</span> <span class="n">silhouette_score</span>
<span class="kn">from</span><span class="w"> </span><span class="nn">sklearn.decomposition</span><span class="w"> </span><span class="kn">import</span> <span class="n">PCA</span>
</pre></div>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 4: As a feature selection process, you decide only use 'Phenols' and 'Flavanoids' features. Subset the df dataframe to 'Phenols' and 'Flavanoids' and get a deep copy of df dataframe and save it in df2</strong></p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [44]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">df2</span><span class="o">=</span><span class="p">[</span><span class="s1">'Phenols'</span><span class="p">,</span><span class="s1">'Flavanoids'</span><span class="p">]</span><span class="o">.</span><span class="n">copy</span><span class="p">()</span>
</pre></div>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 5: Scale the data in df2 data frame and save it to scaled_data, then print the mean and std of scaled_data to make sure the data is scaled</strong></p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [45]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">scaler</span><span class="o">=</span><span class="n">StandardScaler</span><span class="p">()</span>
<span class="n">scaled_data</span><span class="o">=</span><span class="n">scaler</span><span class="o">.</span><span class="n">fit_transform</span><span class="p">(</span><span class="n">df2</span><span class="p">)</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child">
<div class="jp-OutputPrompt jp-OutputArea-prompt"></div>
<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="application/vnd.jupyter.stderr" tabindex="0">
<pre>
<span class="ansi-red-fg">---------------------------------------------------------------------------</span>
<span class="ansi-red-fg">ValueError</span>                                Traceback (most recent call last)
<span class="ansi-cyan-fg">Cell</span><span class="ansi-cyan-fg"> </span><span class="ansi-green-fg">In[45]</span><span class="ansi-green-fg">, line 2</span>
<span class="ansi-green-fg">      1</span> scaler=StandardScaler()
<span class="ansi-green-fg">----&gt; </span><span class="ansi-green-fg">2</span> scaled_data=scaler.fit_transform(df2)

<span class="ansi-cyan-fg">File </span><span class="ansi-green-fg">/opt/anaconda3/lib/python3.14/site-packages/sklearn/utils/_set_output.py:327</span>, in <span class="ansi-cyan-fg">_wrap_method_output.&lt;locals&gt;.wrapped</span><span class="ansi-blue-fg">(self, X, *args, **kwargs)</span>
<span class="ansi-green-fg">    325</span> <span style="color: rgb(175,0,255)">@wraps</span>(f)
<span class="ansi-green-fg">    326</span> <span class="ansi-bold" style="color: rgb(0,135,0)">def</span><span style="color: rgb(188,188,188)"> </span><span class="ansi-blue-fg">wrapped</span>(<span style="color: rgb(0,135,0)">self</span>, X, *args, **kwargs):
<span class="ansi-green-fg">--&gt; </span><span class="ansi-green-fg">327</span>     data_to_wrap = <span class="ansi-black-fg ansi-yellow-bg">f</span><span class="ansi-black-fg ansi-yellow-bg">(</span><span class="ansi-black-fg ansi-yellow-bg">self</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">X</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">args</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">kwargs</span><span class="ansi-black-fg ansi-yellow-bg">)</span>
<span class="ansi-green-fg">    328</span>     <span class="ansi-bold" style="color: rgb(0,135,0)">if</span> <span style="color: rgb(0,135,0)">isinstance</span>(data_to_wrap, <span style="color: rgb(0,135,0)">tuple</span>):
<span class="ansi-green-fg">    329</span>         <span style="color: rgb(95,135,135)"># only wrap the first output for cross decomposition</span>
<span class="ansi-green-fg">    330</span>         return_tuple = (
<span class="ansi-green-fg">    331</span>             _wrap_data_with_container(method, data_to_wrap[<span class="ansi-green-fg">0</span>], X, <span style="color: rgb(0,135,0)">self</span>),
<span class="ansi-green-fg">    332</span>             *data_to_wrap[<span class="ansi-green-fg">1</span>:],
<span class="ansi-green-fg">    333</span>         )

<span class="ansi-cyan-fg">File </span><span class="ansi-green-fg">/opt/anaconda3/lib/python3.14/site-packages/sklearn/base.py:969</span>, in <span class="ansi-cyan-fg">TransformerMixin.fit_transform</span><span class="ansi-blue-fg">(self, X, y, **fit_params)</span>
<span class="ansi-green-fg">    954</span>         warnings.warn(
<span class="ansi-green-fg">    955</span>             (
<span class="ansi-green-fg">    956</span>                 <span class="ansi-yellow-fg">f</span><span class="ansi-yellow-fg">"</span><span class="ansi-yellow-fg">This object (</span><span class="ansi-bold" style="color: rgb(175,95,135)">{</span><span style="color: rgb(0,135,0)">self</span>.<span class="ansi-blue-fg">__class__</span>.<span class="ansi-blue-fg">__name__</span><span class="ansi-bold" style="color: rgb(175,95,135)">}</span><span class="ansi-yellow-fg">) has a `transform`</span><span class="ansi-yellow-fg">"</span>
<span class="ansi-green-fg">   (...)</span><span class="ansi-green-fg">    964</span>             <span class="ansi-bold" style="color: rgb(215,95,95)">UserWarning</span>,
<span class="ansi-green-fg">    965</span>         )
<span class="ansi-green-fg">    967</span> <span class="ansi-bold" style="color: rgb(0,135,0)">if</span> y <span class="ansi-bold" style="color: rgb(175,0,255)">is</span> <span class="ansi-bold" style="color: rgb(0,135,0)">None</span>:
<span class="ansi-green-fg">    968</span>     <span style="color: rgb(95,135,135)"># fit method of arity 1 (unsupervised transformation)</span>
<span class="ansi-green-fg">--&gt; </span><span class="ansi-green-fg">969</span>     <span class="ansi-bold" style="color: rgb(0,135,0)">return</span> <span class="ansi-black-fg ansi-yellow-bg">self</span><span class="ansi-black-fg ansi-yellow-bg">.</span><span class="ansi-black-fg ansi-yellow-bg">fit</span><span class="ansi-black-fg ansi-yellow-bg">(</span><span class="ansi-black-fg ansi-yellow-bg">X</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">fit_params</span><span class="ansi-black-fg ansi-yellow-bg">)</span>.transform(X)
<span class="ansi-green-fg">    970</span> <span class="ansi-bold" style="color: rgb(0,135,0)">else</span>:
<span class="ansi-green-fg">    971</span>     <span style="color: rgb(95,135,135)"># fit method of arity 2 (supervised transformation)</span>
<span class="ansi-green-fg">    972</span>     <span class="ansi-bold" style="color: rgb(0,135,0)">return</span> <span style="color: rgb(0,135,0)">self</span>.fit(X, y, **fit_params).transform(X)

<span class="ansi-cyan-fg">File </span><span class="ansi-green-fg">/opt/anaconda3/lib/python3.14/site-packages/sklearn/preprocessing/_data.py:928</span>, in <span class="ansi-cyan-fg">StandardScaler.fit</span><span class="ansi-blue-fg">(self, X, y, sample_weight)</span>
<span class="ansi-green-fg">    926</span> <span style="color: rgb(95,135,135)"># Reset internal state before fitting</span>
<span class="ansi-green-fg">    927</span> <span style="color: rgb(0,135,0)">self</span>._reset()
<span class="ansi-green-fg">--&gt; </span><span class="ansi-green-fg">928</span> <span class="ansi-bold" style="color: rgb(0,135,0)">return</span> <span class="ansi-black-fg ansi-yellow-bg">self</span><span class="ansi-black-fg ansi-yellow-bg">.</span><span class="ansi-black-fg ansi-yellow-bg">partial_fit</span><span class="ansi-black-fg ansi-yellow-bg">(</span><span class="ansi-black-fg ansi-yellow-bg">X</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">y</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">sample_weight</span><span class="ansi-black-fg ansi-yellow-bg">)</span>

<span class="ansi-cyan-fg">File </span><span class="ansi-green-fg">/opt/anaconda3/lib/python3.14/site-packages/sklearn/base.py:1403</span>, in <span class="ansi-cyan-fg">_fit_context.&lt;locals&gt;.decorator.&lt;locals&gt;.wrapper</span><span class="ansi-blue-fg">(estimator, *args, **kwargs)</span>
<span class="ansi-green-fg">   1393</span>     estimator._validate_params()
<span class="ansi-green-fg">   1395</span> <span class="ansi-bold" style="color: rgb(0,135,0)">with</span> (
<span class="ansi-green-fg">   1396</span>     config_context(
<span class="ansi-green-fg">   1397</span>         skip_parameter_validation=(
<span class="ansi-green-fg">   (...)</span><span class="ansi-green-fg">   1401</span>     callback_management_context(estimator),
<span class="ansi-green-fg">   1402</span> ):
<span class="ansi-green-fg">-&gt; </span><span class="ansi-green-fg">1403</span>     <span class="ansi-bold" style="color: rgb(0,135,0)">return</span> <span class="ansi-black-fg ansi-yellow-bg">fit_method</span><span class="ansi-black-fg ansi-yellow-bg">(</span><span class="ansi-black-fg ansi-yellow-bg">estimator</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">args</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">kwargs</span><span class="ansi-black-fg ansi-yellow-bg">)</span>

<span class="ansi-cyan-fg">File </span><span class="ansi-green-fg">/opt/anaconda3/lib/python3.14/site-packages/sklearn/preprocessing/_data.py:965</span>, in <span class="ansi-cyan-fg">StandardScaler.partial_fit</span><span class="ansi-blue-fg">(self, X, y, sample_weight)</span>
<span class="ansi-green-fg">    963</span> xp, _, X_device = get_namespace_and_device(X)
<span class="ansi-green-fg">    964</span> first_call = <span class="ansi-bold" style="color: rgb(175,0,255)">not</span> <span style="color: rgb(0,135,0)">hasattr</span>(<span style="color: rgb(0,135,0)">self</span>, <span class="ansi-yellow-fg">"</span><span class="ansi-yellow-fg">n_samples_seen_</span><span class="ansi-yellow-fg">"</span>)
<span class="ansi-green-fg">--&gt; </span><span class="ansi-green-fg">965</span> X = <span class="ansi-black-fg ansi-yellow-bg">validate_data</span><span class="ansi-black-fg ansi-yellow-bg">(</span>
<span class="ansi-green-fg">    966</span> <span class="ansi-black-fg ansi-yellow-bg">    </span><span class="ansi-black-fg ansi-yellow-bg">self</span><span class="ansi-black-fg ansi-yellow-bg">,</span>
<span class="ansi-green-fg">    967</span> <span class="ansi-black-fg ansi-yellow-bg">    </span><span class="ansi-black-fg ansi-yellow-bg">X</span><span class="ansi-black-fg ansi-yellow-bg">,</span>
<span class="ansi-green-fg">    968</span> <span class="ansi-black-fg ansi-yellow-bg">    </span><span class="ansi-black-fg ansi-yellow-bg">accept_sparse</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">(</span><span class="ansi-black-fg ansi-yellow-bg">"</span><span class="ansi-black-fg ansi-yellow-bg">csr</span><span class="ansi-black-fg ansi-yellow-bg">"</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">"</span><span class="ansi-black-fg ansi-yellow-bg">csc</span><span class="ansi-black-fg ansi-yellow-bg">"</span><span class="ansi-black-fg ansi-yellow-bg">)</span><span class="ansi-black-fg ansi-yellow-bg">,</span>
<span class="ansi-green-fg">    969</span> <span class="ansi-black-fg ansi-yellow-bg">    </span><span class="ansi-black-fg ansi-yellow-bg">dtype</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">supported_float_dtypes</span><span class="ansi-black-fg ansi-yellow-bg">(</span><span class="ansi-black-fg ansi-yellow-bg">xp</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">X_device</span><span class="ansi-black-fg ansi-yellow-bg">)</span><span class="ansi-black-fg ansi-yellow-bg">,</span>
<span class="ansi-green-fg">    970</span> <span class="ansi-black-fg ansi-yellow-bg">    </span><span class="ansi-black-fg ansi-yellow-bg">ensure_all_finite</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">"</span><span class="ansi-black-fg ansi-yellow-bg">allow-nan</span><span class="ansi-black-fg ansi-yellow-bg">"</span><span class="ansi-black-fg ansi-yellow-bg">,</span>
<span class="ansi-green-fg">    971</span> <span class="ansi-black-fg ansi-yellow-bg">    </span><span class="ansi-black-fg ansi-yellow-bg">reset</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">first_call</span><span class="ansi-black-fg ansi-yellow-bg">,</span>
<span class="ansi-green-fg">    972</span> <span class="ansi-black-fg ansi-yellow-bg">)</span>
<span class="ansi-green-fg">    973</span> n_features = X.shape[<span class="ansi-green-fg">1</span>]
<span class="ansi-green-fg">    975</span> callback_ctx = <span style="color: rgb(0,135,0)">self</span>._init_callback_context()

<span class="ansi-cyan-fg">File </span><span class="ansi-green-fg">/opt/anaconda3/lib/python3.14/site-packages/sklearn/utils/validation.py:3041</span>, in <span class="ansi-cyan-fg">validate_data</span><span class="ansi-blue-fg">(_estimator, X, y, reset, validate_separately, skip_check_array, **check_params)</span>
<span class="ansi-green-fg">   3039</span>         out = X, y
<span class="ansi-green-fg">   3040</span> <span class="ansi-bold" style="color: rgb(0,135,0)">elif</span> <span class="ansi-bold" style="color: rgb(175,0,255)">not</span> no_val_X <span class="ansi-bold" style="color: rgb(175,0,255)">and</span> no_val_y:
<span class="ansi-green-fg">-&gt; </span><span class="ansi-green-fg">3041</span>     out = <span class="ansi-black-fg ansi-yellow-bg">check_array</span><span class="ansi-black-fg ansi-yellow-bg">(</span><span class="ansi-black-fg ansi-yellow-bg">X</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">input_name</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">"</span><span class="ansi-black-fg ansi-yellow-bg">X</span><span class="ansi-black-fg ansi-yellow-bg">"</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">*</span><span class="ansi-black-fg ansi-yellow-bg">check_params</span><span class="ansi-black-fg ansi-yellow-bg">)</span>
<span class="ansi-green-fg">   3042</span> <span class="ansi-bold" style="color: rgb(0,135,0)">elif</span> no_val_X <span class="ansi-bold" style="color: rgb(175,0,255)">and</span> <span class="ansi-bold" style="color: rgb(175,0,255)">not</span> no_val_y:
<span class="ansi-green-fg">   3043</span>     out = _check_y(y, **check_params)

<span class="ansi-cyan-fg">File </span><span class="ansi-green-fg">/opt/anaconda3/lib/python3.14/site-packages/sklearn/utils/validation.py:1038</span>, in <span class="ansi-cyan-fg">check_array</span><span class="ansi-blue-fg">(array, accept_sparse, accept_large_sparse, dtype, order, copy, force_writeable, ensure_all_finite, ensure_non_negative, ensure_2d, allow_nd, ensure_min_samples, ensure_min_features, estimator, input_name)</span>
<span class="ansi-green-fg">   1036</span>         array = xp.astype(array, dtype, copy=<span class="ansi-bold" style="color: rgb(0,135,0)">False</span>)
<span class="ansi-green-fg">   1037</span>     <span class="ansi-bold" style="color: rgb(0,135,0)">else</span>:
<span class="ansi-green-fg">-&gt; </span><span class="ansi-green-fg">1038</span>         array = <span class="ansi-black-fg ansi-yellow-bg">_asarray_with_order</span><span class="ansi-black-fg ansi-yellow-bg">(</span><span class="ansi-black-fg ansi-yellow-bg">array</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">order</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">order</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">dtype</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">dtype</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">xp</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">xp</span><span class="ansi-black-fg ansi-yellow-bg">)</span>
<span class="ansi-green-fg">   1039</span> <span class="ansi-bold" style="color: rgb(0,135,0)">except</span> ComplexWarning <span class="ansi-bold" style="color: rgb(0,135,0)">as</span> complex_warning:
<span class="ansi-green-fg">   1040</span>     <span class="ansi-bold" style="color: rgb(0,135,0)">raise</span> <span class="ansi-bold" style="color: rgb(215,95,95)">ValueError</span>(
<span class="ansi-green-fg">   1041</span>         <span class="ansi-yellow-fg">"</span><span class="ansi-yellow-fg">Complex data not supported</span><span class="ansi-bold" style="color: rgb(175,95,0)">\n</span><span class="ansi-bold" style="color: rgb(175,95,135)">{}</span><span class="ansi-bold" style="color: rgb(175,95,0)">\n</span><span class="ansi-yellow-fg">"</span>.format(array)
<span class="ansi-green-fg">   1042</span>     ) <span class="ansi-bold" style="color: rgb(0,135,0)">from</span><span style="color: rgb(188,188,188)"> </span><span class="ansi-blue-intense-fg ansi-bold">complex_warning</span>

<span class="ansi-cyan-fg">File </span><span class="ansi-green-fg">/opt/anaconda3/lib/python3.14/site-packages/sklearn/utils/_array_api.py:983</span>, in <span class="ansi-cyan-fg">_asarray_with_order</span><span class="ansi-blue-fg">(array, dtype, order, copy, xp, device)</span>
<span class="ansi-green-fg">    981</span>     array = numpy.array(array, order=order, dtype=dtype)
<span class="ansi-green-fg">    982</span> <span class="ansi-bold" style="color: rgb(0,135,0)">else</span>:
<span class="ansi-green-fg">--&gt; </span><span class="ansi-green-fg">983</span>     array = <span class="ansi-black-fg ansi-yellow-bg">numpy</span><span class="ansi-black-fg ansi-yellow-bg">.</span><span class="ansi-black-fg ansi-yellow-bg">asarray</span><span class="ansi-black-fg ansi-yellow-bg">(</span><span class="ansi-black-fg ansi-yellow-bg">array</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">order</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">order</span><span class="ansi-black-fg ansi-yellow-bg">,</span><span class="ansi-black-fg ansi-yellow-bg"> </span><span class="ansi-black-fg ansi-yellow-bg">dtype</span><span class="ansi-black-fg ansi-yellow-bg">=</span><span class="ansi-black-fg ansi-yellow-bg">dtype</span><span class="ansi-black-fg ansi-yellow-bg">)</span>
<span class="ansi-green-fg">    985</span> <span style="color: rgb(95,135,135)"># At this point array is a NumPy ndarray. We convert it to an array</span>
<span class="ansi-green-fg">    986</span> <span style="color: rgb(95,135,135)"># container that is consistent with the input's namespace.</span>
<span class="ansi-green-fg">    987</span> <span class="ansi-bold" style="color: rgb(0,135,0)">return</span> xp.asarray(array)

<span class="ansi-red-fg">ValueError</span>: could not convert string to float: 'Phenols'</pre>
</div>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [23]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">scaled_data</span><span class="o">.</span><span class="n">mean</span><span class="p">()</span>
<span class="n">scaled_data</span><span class="o">.</span><span class="n">std</span><span class="p">()</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child jp-OutputArea-executeResult">
<div class="jp-OutputPrompt jp-OutputArea-prompt">Out[23]:</div>
<div class="jp-RenderedText jp-OutputArea-output jp-OutputArea-executeResult" data-mime-type="text/plain" tabindex="0">
<pre>np.float64(1.0)</pre>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 6: Identifying the number of optimal clusters</strong></p>
<p>a. Type a code to generate elbow graph to help you to get the number of optimal clusters</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [24]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">inertia</span><span class="o">=</span><span class="p">[]</span>
<span class="k">for</span> <span class="n">k</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">1</span><span class="p">,</span><span class="mi">11</span><span class="p">):</span>
    <span class="n">kmeans</span><span class="o">=</span><span class="n">KMeans</span><span class="p">(</span><span class="n">n_clusters</span><span class="o">=</span><span class="n">k</span><span class="p">,</span> <span class="n">n_init</span><span class="o">=</span><span class="mi">10</span><span class="p">,</span><span class="n">random_state</span><span class="o">=</span><span class="mi">0</span><span class="p">)</span>
    <span class="n">kmeans</span><span class="o">.</span><span class="n">fit</span><span class="p">(</span><span class="n">scaled_data</span><span class="p">)</span>
    <span class="n">inertia</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">kmeans</span><span class="o">.</span><span class="n">inertia_</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="nb">range</span><span class="p">(</span><span class="mi">1</span><span class="p">,</span><span class="mi">11</span><span class="p">),</span><span class="n">inertia</span><span class="p">,</span><span class="n">marker</span><span class="o">=</span><span class="s1">'o'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">xlabel</span><span class="p">(</span><span class="s1">'Number of Clusters'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">ylabel</span><span class="p">(</span><span class="s1">'Inertia'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">title</span><span class="p">(</span><span class="s1">'Elbow Graph'</span><span class="p">)</span>
<span class="n">plt</span><span class="o">.</span><span class="n">show</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child jp-OutputArea-executeResult">
<div class="jp-OutputPrompt jp-OutputArea-prompt">Out[24]:</div>
<div class="jp-RenderedText jp-OutputArea-output jp-OutputArea-executeResult" data-mime-type="text/plain" tabindex="0">
<pre>&lt;function matplotlib.pyplot.show(close=None, block=None)&gt;</pre>
</div>
</div>
<div class="jp-OutputArea-child">
<div class="jp-OutputPrompt jp-OutputArea-prompt"></div>
<div class="jp-RenderedImage jp-OutputArea-output" tabindex="0">
<img alt="No description has been provided for this image" class="" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAjwAAAHGCAYAAABw7lF4AAAAOnRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjExLjAsIGh0dHBzOi8vbWF0cGxvdGxpYi5vcmcvlcelbwAAAAlwSFlzAAAPYQAAD2EBqD+naQAAUPpJREFUeJzt3Xl4U2X6PvA7adq0TZt036BQKEuBFmSV1bIVAVkElcqIy4iiKK4DI6j8EDdGnFEUFRzcviMiAiLIIiCr7CBrCwVKKbR0b2mTbknb5Pz+aBMa20Ba0p40uT/XlavlnDcnT8KluXnPc94jEQRBABEREZEDk4pdABEREVFTY+AhIiIih8fAQ0RERA6PgYeIiIgcHgMPEREROTwGHiIiInJ4DDxERETk8Bh4iIiIyOEx8BDRHfnpp5+wfv16s23/+9//sGnTJpEqcgz8DIlsS8KVlonorzZs2ICrV69a3P/UU0/By8sLANC/f394eXlh586dpv1RUVGIiorChg0bmrjSO5eWloZjx44hLy8PSqUSrVu3Rs+ePaFUKkWtqyV9hkQtgUzsAojI/ixfvhy7d+/Gc889V+9+vV7fzBXZ3pUrVzBz5kzs27cP99xzD9q3b4+ysjIcPnwYGRkZmDRpEr755hvI5XKxSyUiG2DgIaJ6ubm5YcmSJWKX0SQuXbqEAQMGoFOnTrh8+TJat25ttn/9+vWYOXMmysvLGXiIHAQDDxE1qRMnTuDEiRMICAjAvffeC4VCUWeMXq/Hvn37cOnSJXh4eGDQoEHo0KGDaf/OnTuRmpqKp59+2rQtISEBu3btQt++fTFo0CDT9h9//BFyuRyTJ0+2WNOMGTOg1+vx66+/IjAwsM7+yZMno3v37nB3dzdt+9///gdfX1+MHz8eCQkJOHLkCCIjIzF8+HBs2rQJKSkpAAAXFxf4+/tj0KBBaNu2rdlxax/Dms+l9ns9fPgwfH19MWbMGNPpRCKyHgMPETWZOXPm4M8//0Tbtm2xe/duAMC2bdvQtWtX05jLly9j4sSJKCgoQFxcHPLz8zF9+nQ888wzWLp0KaRSKS5evIhZs2Zh3LhxCA0NBQB89tln+O9//4t7770X27ZtAwDodDo89dRTeP755y0GnuTkZOzbtw9PP/10vWHHqHbgAoD3338fUVFROHToEA4dOoSwsDAkJCRg+PDhyM3NNfU8VVRUICkpCY899hjeeecdzJs3r84x/vjjj9t+LkZvv/029uzZg3bt2mHbtm2YM2cOjhw5gpCQkNt9/ERUCwMPEdWrsrKy3lNaPj4+eOKJJ277/KNHj2LgwIHYs2cPAKCwsBBDhgzBgw8+iMTEREilUhgMBkyePBnl5eU4ffq06Uv8xx9/xN/+9jd06NABr7zyCkaOHAkA2LFjBx5//HEAwO+//46YmBj88ccf0Ol0kMvlOHjwIMrKykzj63P8+HEAQO/evRvycQAAjh07hgEDBmDfvn0AgOzsbADA9OnT64z99ttv8dRTT2H8+PGIjo5u0OdSu9ahQ4eaxl6/fh0dO3bEBx98gI8//rjB9RM5M16WTkT1EgQBV69erfPIyMiw6vkGgwGvvPKK6c++vr6YO3cukpKSTIHhwIEDSEhIwOzZs81mLKZOnYo+ffrg888/BwB07twZ4eHh2LFjBwAgJSUFqampWLRoEbRaLfbv3w+gOgTJ5XIMGTLEYl2FhYUAqoPbX9/vkiVLzB7nzp0zG1NZWWn2nmrXnJubi59//hmff/45lixZgszMTBgMBhw+fLjBn0ttL7zwgun31q1bY9iwYdi7d6/F90dE9eMMDxHV606blrt06QJXV1ezbT169AAAJCYmYtiwYaZA0bNnzzrP79mzJ1asWAGtVgt3d3fExcVh06ZNEAQBv//+O/z9/TFmzBh0794dv//+O0aOHInff/8dgwcPhoeHh8W6jJebl5SUmG03BjwASE9Px/r167FixQp069bNNCYqKgpubm51jrl48WK8+eab6NWrF6Kjo6FQKFBVVQWgOgg19HOpPdbFxcVsbFhYGP7880+L74+I6scZHiJqEn/9ogYAmaz631gGgwHAzcvbjdvrG2scExcXh7y8PJw6dQq///47RowYAalUilGjRmHHjh0oKCjAqVOnEBcXd8u6jOHi7NmzZtulUqlpZmfmzJn1Ptff37/OtqSkJMydOxfz5s3DkSNH8NVXX+GTTz7B7NmzAVQHqdqs+VyM6mtOlslkqKiosPT2iMgCBh4iahKXLl2q82WflJQEAOjYsaPZT+P22s6fP4/Q0FDT1UsjR46ERCLBb7/9hj179piCTVxcHM6cOYMff/wRBoPhtoEnJiYG3bt3x5o1a1BWVnZnbxLA6dOnIQgCJkyYYLb91KlT9Y635nMhIttj4CGiJlFcXIxVq1aZ/lxRUYGPPvoIYWFhGDFiBABg2LBhCA8Px8cff2wWPv744w/s27cPf//7303bAgICcNddd2Hp0qUoLCzEqFGjAABDhgyBXC7Hu+++i4CAgHpPj9UmkUiwfPlyFBYW4tFHH6039Px1puVWIiIiAFRfOm5UWlpq6j/6K2s+FyKyPfbwEFG9LF2lBQAPPPAAwsPDb/n8oUOHYsuWLdi1axfatm2LzZs348KFC9i8ebNpMT83NzesWbMG48aNQ79+/TB58mTk5+fju+++w7333ov58+ebHTMuLg6LFy9Gp06d0KZNGwCAu7s7hgwZgt9//x3x8fGQSCS3fW8DBgzArl278OSTT6J9+/aYOHEi2rdvD61Wi8uXL2Pjxo2IjIxE586drTrW+PHjMWvWLJw5cwYKhQKbN2/G3LlzTZecN/RzISLbY+AhojomTZqEqKgoi/fTKi8vN/3+8MMP1/mifvzxxxEUFIQnnngC69evx8mTJxEfH4+HH364zqrG/fv3x+XLl/Hzzz/j0qVLCAoKwq+//lrvpeWPPPIIdDod+vbta7b95ZdfRteuXXH//fdb/R4HDRqEpKQk7N+/H0ePHkV+fj68vb0RGxuLWbNm4e677673PdVnw4YNWL9+PU6fPg0vLy+sXbsWbdu2xUsvvVTnOADw/fff3/ZzsfR6I0aMgK+vr9Xvk4iq8eahRETNhDcEJRIPe3iIiIjI4THwEBERkcNjDw8RUTO5VR8QETUt9vAQERGRw+MpLSIiInJ4DDxERETk8NjDU8NgMCAzMxPe3t5WLVxGRERE4hMEAcXFxQgLC4NUankeh4GnRmZm5m1XjiUiIiL7lJ6eXmcBz9oYeGp4e3sDqP7AlEqlyNUQERGRNTQaDcLDw03f45Yw8NQwnsZSKpUMPERERC3M7dpR2LRMREREDo+Bh4iIiBweAw8RERE5PAYeIiIicngMPEREROTwGHiIiIjI4THwEBERkcNj4CEiIiKHx8BDREREDo8rLTchvUHAsdQbyC3WIsjbHf3a+cFFyhuTEhERNTe7DzwGgwEGg8Fsm0QigYuLi0gVWWdbYhYWbjqPLLXWtC1U5Y4F47tidHSoiJURERE5H1FPaSUnJ+Oxxx5DcHAwFAoF+vXrh02bNpmNee655+Dm5gZ3d3fTo3fv3nWO9eGHH6JVq1ZwdXVFz549sW/fvuZ6G3VsS8zCzJUnzcIOAGSrtZi58iS2JWaJVBkREZFzEjXwfPHFF5gwYQKSkpKQnZ2NBx54AJMmTcLp06fNxk2ePBlVVVWmx1/3//e//8XChQvx9ddfIz8/H2PHjsXYsWNx9erVZnsvRnqDgIWbzkOoZ59x28JN56E31DeCiIiImoKogefjjz/Ggw8+CD8/P3h7e2POnDmQSCQ4ceJEg47zn//8B9OnT8fo0aOhUqnw7rvvws/PD8uXL2+iyi07lnqjzsxObQKALLUWx1JvNF9RRERETk70q7QEQUBVVRVu3LiBDz74AEqlEnFxcWZjfvvtN8jlcgQGBmLy5MlISUkx7btx4wYuXbqE2NhY0zaJRIKhQ4fi0KFDzfY+jHKLLYedxowjIiKiOyd64Pn999/h7u4Of39/LF68GKtWrUKbNm1M+zt16oR169ahsLAQhw4dglarRWxsLIqKigAA2dnZAIDAwECz4wYFBSEnJ8fi6+p0Omg0GrOHLQR5u9t0HBEREd050QPPqFGjUFVVhcLCQsydOxcTJkzA4cOHTftfffVVjBkzBp6enujYsSN+/PFHFBQU4KeffrrlcQ0GAyQSy5eAL1q0CCqVyvQIDw+3yfvp184PoSp3WHplCaqv1urXzs8mr0dERES3J3rgMfLx8cFrr72G7t2749tvv7U4zhhOLl++DAAIDa2+xDs3N9dsXF5eHkJCQiweZ968eVCr1aZHenq6Dd4F4CKVYMH4rgBQJ/QY/7xgfFeux0NERNSM7CbwGOl0OkillssqLCxEWloaWrVqBQDw9fVFly5dsGfPHtMYQRCwZ88eDBw40OJx5HI5lEql2cNWRkeHYtm0XghRmZ+2CvCSY9m0XlyHh4iIqJmJFnhKS0sxadIkHDlyBBqNBmlpafjnP/+JpKQkPPbYYwCqw8/48eNx6NAhqNVqJCQkYMqUKVCpVHjkkUdMx5ozZw6++eYbbNy4Ebm5uZg9ezY0Gg1mzpwp1tvD6OhQHHhtOH58uj/aBygAAK+N7sywQ0REJALRVlpWKBR45pln8Prrr+PUqVNQKBSmBQONMzNyuRyzZs3Cm2++iVOnTsHX1xdDhgzB119/bdak/Pe//x3FxcV45ZVXkJOTg5iYGOzYscNmfTmN5SKVYECkP2I7B+JKfinOZxWLWg8REZGzkgiCwBXwAGg0GqhUKqjVapue3gKAn09cxz/WnkG/CD+seXaATY9NRETkzKz9/ra7Hh5HFN1KBQA4l6mGgSssExERNTsGnmYQGaiAu6sUpRV6XC0oFbscIiIip8PA0wxkLlJ0Ca2eZkvIUItcDRERkfNh4Gkm0WHG01q2WdGZiIiIrMfA00xiavp4Eq5zhoeIiKi5MfA0k26tqk9pJWaqwQvjiIiImhcDTzPpFOwNNxcpirVVSL9RLnY5REREToWBp5m4ukgRFeoNgI3LREREzY2Bpxl1q2lcTsxk4CEiImpODDzNyNi4nMgZHiIiombFwNOMoo2NyxlsXCYiImpODDzNqHOIN2RSCQrLKpGp1opdDhERkdNg4GlGcpkLOgXXNC5zPR4iIqJmw8DTzIyntc6xcZmIiKjZMPA0MzYuExERNT8GnmbWzXiLiQwNG5eJiIiaCQNPM+sSooRUAuSX6JBbrBO7HCIiIqfAwNPMPNxc0DGIjctERETNiYFHBLVvJEpERERNj4FHBDcblzUiV0JEROQcGHhEEM0rtYiIiJoVA48IuoYqIZEA2Rot8ti4TERE1OQYeESgkMvQPkABgH08REREzYGBRyTG01rneFqLiIioyTHwiISNy0RERM2HgUck3cKMKy5zhoeIiKipMfCIxLgWT0ZROQpLK0SuhoiIyLEx8IhE6e6KCH9PAGxcJiIiamoMPCLqxj4eIiKiZsHAIyJT4zJneIiIiJoUA4+IosO44jIREVFzYOARUbew6sblawVlUJdXilwNERGR42LgEZGvwg2tfT0AAOcz2cdDRETUVBh4RMbTWkRERE2PgUdk0TXr8bBxmYiIqOkw8IjMeE8trrhMRETUdBh4RGYMPKn5pSjRVYlcDRERkWNi4BFZgJccoSp3CAKQlMXGZSIioqbAwGMHTDcSvc7TWkRERE1B1MBTUFCA119/Hb1790bnzp0xefJkHD16tM64VatW4e6770ZERATGjx+PxMTERo2xV2xcJiIialqiBp5//OMfCAoKwnfffYcNGzagdevWGDZsGC5evGgas27dOjzxxBN4+umnsWXLFgQEBGDo0KHIzc1t0Bh7ZrrFBBuXiYiImoREEARBrBcXBAESicT0Z71eD3d3dyxfvhzTp08HANx1113o27cvVqxYAQCoqqpCWFgYnn/+eSxYsMDqMbej0WigUqmgVquhVCpt+TZvK0ejxd3v74JUApxbOBoebi7N+vpEREQtlbXf36LO8NQOO4Ig4IcffoBMJsPgwYMBVL+JM2fOIC4uzjROJpNhxIgR+OOPP6weY++Cle4I9JbDIABJ2WxcJiIisjXRm5b37NmDkJAQeHl54aWXXsLGjRvRuXNnAEBGRgYAIDg42Ow5wcHByMzMtHpMfXQ6HTQajdlDTNE199XiaS0iIiLbEz3wDBo0CKdPn8bRo0cxbdo0TJkyBefOnQNQPesDVM/Y1CaTyaDX660eU59FixZBpVKZHuHh4TZ7T40RzT4eIiKiJiN64HFzc0NISAiio6OxdOlShIeH44svvgAABAYGAgDy8/PNnpOXl4egoCCrx9Rn3rx5UKvVpkd6errN3lNj3Fxxmae0iIiIbE30wPNX7u7u0Gq1AKrDTEREBA4cOGA2Zv/+/ejXr5/VY+ojl8uhVCrNHmIyBp7knGJoKy3PTBEREVHDiRZ4ysrK8MILL+D69esAgIqKCnz66ac4ceIEHnroIdO4WbNm4auvvsKJEyeg1+vx0Ucf4fr165gxY0aDxti7MJU7fD1dUWUQcCmnWOxyiIiIHIrs9kOahoeHB3r06IHhw4cjJycHOp0OXbp0wbp16zB69GjTuFdffRU5OTm45557YDAYEBgYiHXr1iEqKqpBY+ydRCJBdCsV9ifnIyFDje6tfcQuiYiIyGGIug6PUUlJCTw8PODiYnn9maqqKhQXF8PHx8fscvaGjrFEzHV4jD7YdgHL9qZgar82WDQ5RpQaiIiIWhJrv79Fm+GpzcvL67ZjZDIZfH1973iMPTOuuHyOt5ggIiKyKbtrWnZm0TU3Eb2QVYyKKoPI1RARETkOBh47Eu7nAaW7DBV6A5Jz2bhMRERkKww8dsTYuAxwAUIiIiJbYuCxMzcDDxcgJCIishUGHjtjCjxsXCYiIrIZBh47Y7yJaFKWBlV6Ni4TERHZAgOPnYnwV8BLLoO20oCUvFKxyyEiInIIDDx2RiqVoGvNLE8CG5eJiIhsgoHHDhnX4+GVWkRERLbBwGOHoltVz/BwxWUiIiLbYOCxQzdvMaGB3iD6rc6IiIhaPAYeO9Q+0Aseri4oq9AjNZ+Ny0RERHeKgccOudRqXGYfDxER0Z1j4LFT0Qw8RERENsPAY6e6ccVlIiIim2HgsVOmxuUMDQxsXCYiIrojDDx2qkOQF9xkUhTrqpB2o0zscoiIiFo0Bh475eoiRZdQrrhMRERkCww8dszUuMw+HiIiojvCwGPHomv18RAREVHjMfDYMWPjckKGGoLAxmUiIqLGYuCxYx2DveDqIoG6vBLXC8vFLoeIiKjFYuCxY3KZCzqHeAPgjUSJiIjuBAOPnYsOu3lai4iIiBqHgcfOmVZcZuMyERFRozHw2LkYU+Bh4zIREVFjMfDYuagQb7hIJSgorUC2Rit2OURERC0SA4+dc3d1QccgLwA8rUVERNRYDDwtQHQrNi4TERHdCQaeFsB4i4lzDDxERESNwsDTAsS05gwPERHRnWDgaQG6hCohkQC5xTrksnGZiIiowRh4WgBPNxkiA6sbl89lsnGZiIiooRh4WogYNi4TERE1GgNPC9GtpnE5kYGHiIiowRh4WojaKy4TERFRwzDwtBBda2Z4MtVaFJToRK6GiIioZWHgaSG83V3RLkABgI3LREREDSUT88Vzc3OxbNkyHDp0CDKZDIMHD8aLL74IhUJhGrNo0SL8/PPPZs/r0KEDVq9ebbZtz549+Oyzz5CTk4OYmBi8+eabaNWqVbO8j+YS3UqF1PxSJGSocU+nQLHLISIiajFEm+HR6/W4++67AQD/+Mc/8PTTT2PVqlWIi4tDZWWlady1a9egUqmwfPly02P+/Plmx9q1axdGjRqFmJgYzJ8/H2lpaRg0aBA0GseaCTGtuJzJPh4iIqKGEG2Gx8XFBefOnYOnp6dpW2RkJLp3745jx45h0KBBpu2+vr7o06ePxWPNnz8fDz30EN566y0AwD333IPQ0FB8+eWXmDNnTpO9h+YWbWpcdqwgR0RE1NRE7eGpHXZq/7n2DA8AHD16FPfccw/Gjx+PxYsXQ6e72bRbWlqKI0eO4L777jNt8/DwwIgRI7Br164mrL75RYdVB560G2VQl1XeZjQREREZ2VXT8jvvvIOwsDDTqS4A8PLywpNPPom33noLU6ZMwYoVKxAbG4uqqioAwPXr1yEIAsLCwsyOFRYWhrS0NIuvpdPpoNFozB72TuXpinA/DwA8rUVERNQQojYt1/bxxx/jxx9/xPbt2+Hh4WHa/v7778PNzc3050GDBqFTp05Yu3Ytpk6dapoNksvlZsfz8PCoM1NU26JFi7Bw4UIbv4umF9NKhfQb5UjIUGNghwCxyyEiImoR7GKG54svvsDcuXOxbt06DB061Gxf7bADAO3bt0dERATOnj0LAPD39wcAFBQUmI3Lz8837avPvHnzoFarTY/09HQbvJOm163mtFYiL00nIiKymuiBZ/ny5XjllVewdu1ajB8//rbjq6qqkJeXBy+v6ptphoaGIjQ0FMePHzcbd/ToUfTq1cviceRyOZRKpdmjJTA2Lp/jistERERWEzXwrFixAi+//DLWrl2LCRMm1NlfUVGB9957D1qtFkB1M/Ps2bNRXl6OBx980DRu+vTp+Oqrr0yzND/99BOSkpIwffr05nkjzch4afqV/FIUa9m4TEREZA3ReniKiorwzDPPQKVS4e2338bbb79t2jd//nxMnDgRrq6uqKqqQuvWrREYGIjs7GwEBQVhy5Yt6Ny5s9n4lJQUdOzYEWFhYcjNzcXy5cvRu3dvMd5ak/L3kiNM5Y5MtRbnMzW4u73l03ZERERUTSIIgiDGC1dVVeH06dP17ouIiEBAQIDZ2JSUFPj6+iIoKMjiMXNycpCbm4vIyMg6l7zfjkajgUqlglqttvvTWzP+9yd2nM/Bm/d1wVND2otdDhERkWis/f4WbYZHJpPdcjHBv46tPaNjSXBwMIKDg++0NLsX3UqFHedzeE8tIiIiK4netEwNF92qOsEmsnGZiIjIKgw8LZDxSq2UvBKUVVSJXA0REZH9Y+BpgYK83RHkLYdBAJKyeFqLiIjodhh4WqiYmlmehOs8rUVERHQ7DDwtVLdWXHGZiIjIWgw8LZRxAUI2LhMREd0eA08LFdO6eoYnObcE2kq9yNUQERHZNwaeFipE6Q5/hRv0BgEXsovFLoeIiMiuMfC0UBKJxNTHk8DTWkRERLfEwNOCxdQsQMg7pxMREd0aA08LFh1mvFKLgYeIiOhWGHhaMOOKyxezi6GrYuMyERGRJQw8LVhrXw+oPFxRqReQnFMidjlERER2i4GnBZNIJLyRKBERkRUYeFq4aF6pRUREdFsMPC3czcZl3mKCiIjIEgaeFs54E9GkLA0q9QaRqyEiIrJPDDwtXBs/T3jLZaioMuByLhuXiYiI6sPA08JJpRJ05Y1EiYiIbomBxwEYT2sx8BAREdWPgccBGK/UYuMyERFR/Rh4HIBxLZ7zmRroDYLI1RAREdkfBh4H0C7AC55uLiiv1ONKHhuXiYiI/oqBxwG4SCXoGlrTuMwbiRIREdXBwOMgTCsuX2cfDxER0V8x8DiIm43LnOEhIiL6KwYeB1G7cdnAxmUiIiIzDDwOokOgF+QyKUp0VbhaUCp2OURERHaFgcdByFyk6GJqXGYfDxERUW0MPA6EKy4TERHVj4HHgRj7eBh4iIiIzDHwOJBuYTdneASBjctERERGDDwOpFOwN9xcpNBoq5B+o1zscoiIiOwGA48DcZNJ0TnEGwDX4yEiIqqNgcfBmFZcZh8PERGRCQOPg2HjMhERUV0MPA4muqZx+Vymho3LRERENWSNfeL58+exYcMGpKWloaqqymzfV199dceFUeN0DvGGTCrBjdIKZKq1aOXjIXZJREREomtU4Pn1118RHx+P2NhYbN++HRMnTsTJkyeRnp6OsWPHWn0cnU6H1atX49ChQ5DJZBg8eDDi4+MhlZpPPF24cAErVqxATk4OYmJi8Pzzz8PLy6vBY5yBu6sLOgZ7IylLg8QMNQMPERERGnlKa8GCBfj666+xbds2AMCGDRuQkpKCp556CiEhIVYdw2AwoGvXrti7dy969+6Njh07Ys6cOZg8ebLZqZiTJ0+id+/euHHjBoYMGYJ169ZhyJAh0Ol0DRrjTKLD2MdDRERUm0RoRKOHh4cH8vPzoVAo4OrqCo1GAw8PD+Tk5CA6Ohp5eXm3PYYgCMjMzESrVq1M2w4fPoyBAwfi+PHj6NOnDwDg3nvvhUwmw5YtWwAABQUFCA8Px0cffYRnn33W6jG3o9FooFKpoFaroVQqG/R52Jv/Hb6K/7fxHIZ1DsS3f+8ndjlERERNxtrv70bN8Gi1WigUCgBAaGgokpOTAQB6vR7l5dYteCeRSMzCDgC0bt0aAFBYWAig+pTX7t278eCDD5rG+Pv7Y8SIEdi6davVY5yNacVl3kSUiIgIgA2u0ho/fjymT5+OJUuW4OGHH8aQIUMafaylS5fCx8cHd999NwCYGqLbtGljNq5Nmza4cuWK1WPqo9PpoNFozB6OomuoElIJkFesQ45GK3Y5REREomtU4Nm0aZPp93/961/o06cPvvvuO4SFhTX6Cq01a9bgP//5D7788kvTlJSxB8fT09NsrJeXF7RardVj6rNo0SKoVCrTIzw8vFF12yMPNxd0CKpu2GYfDxERUSOv0ho3bpzpd29vbyxbtuyOiti4cSMeffRRfP7555gyZYppu0pVfWrGeIrLqKCgAD4+PlaPqc+8efPw6quvmv6s0WgcKvREh6lwKacECRlqjOgSLHY5REREohJ94cFNmzYhPj4eH3/8cZ0G49atW8PX1xdnz54123727Fl0797d6jH1kcvlUCqVZg9HYrzFRGKG45yqIyIiaiyrA09ERAQiIiLMfrf0sNaWLVvw0EMP4aOPPsJzzz1XZ79EIsEjjzyCr7/+GkVFRQCAffv24fjx45g2bZrVY5yRMfCc401EiYiIrD+l9eabb9b7e2NpNBo88MADUCqV2L17N3bv3m3aN3PmTIwYMQIA8N577+HkyZPo0qULunTpgqNHj+L111/H8OHDTeOtGeNsuoYpIZEAWWot8kt0CPCSi10SERGRaKwOPE899ZTp96KiIsyePbvecf/+97+tOp67uztWrlxZ777IyEjT70qlEgcOHMDx48dN6/y0a9fObLw1Y5yNl1yGdgEKXMkrRWKGGkM7B4ldEhERkWgatfCgRCKxeGPKW+2zZ4608KDRiz+ewq9nMjF7VCfMGt5R7HKIiIhsrkkXHrQkJSUF/v7+tjwk3YEYNi4TEREBaOBl6R06dKj3d6D63liZmZl45JFHbFMZ3bFurWruqcXGZSIicnINCjzGvp2ZM2fW6eFxdXVFREQEhg0bZrvq6I4YbzFxvbAchaUV8FW4iVwRERGROBoUeIzr5Hh5eTn1Jd8thcrDFW39PXGtoAznMjUY3DFA7JKIiIhE0agenscee8zWdVATiTbdSJSntYiIyHk1KvAEBwcjOzvb1rVQEzAuQJjAe2oREZETa1Tgef755zFnzhyUlJTYuh6yseiaxuVzDDxEROTEGnXz0FWrViEpKQnr1q1DeHg43NzMm2ETExNtUhzdOeMprasFZdBoK6F0dxW5IiIioubXqMAzY8YMW9dBTcRX4YZWPh7IKCrHuQwNBkRynSQiInI+jQo8L7/8so3LoKYU3UpZHXgy1Qw8RETklO5opeXy8nIkJSXZqhZqIjFsXCYiIifXqMBTUlKCadOmwcvLC127djVtnzJlCk6cOGGz4sg2upluMcHAQ0REzqlRgWfevHnIyMjA8ePHzbY/8cQTWLhwoU0KI9sxNi5fyS9Fia5K5GqIiIiaX6MCzy+//IKvv/4avXr1Mtvev39/7NmzxyaFke0EessRonSHIABJWbyRKBEROZ9GBZ78/HwEBQUBACQSiWl7eXk5BEGwTWVkU8b1eHhai4iInFGjAs9dd92FrVu3AjAPPJ988gnuvvtu21RGNsUVl4mIyJk16rL0d999F5MnT8ahQ4cAAB988AG2bduGgwcPYvfu3TYtkGzD2MdzLoOntIiIyPk0aoZn5MiR2L59O1JTUxESEoIlS5bA09MT+/btw+DBg21dI9mAcYYnObcY5RV6kashIiJqXo2a4QGAAQMGYOPGjbashZpQsFKOAC858kt0SMrWoFcbX7FLIiIiajZ3tPAgtRwSiYQ3EiUiIqfVqMCTlpaGSZMmISgoCDKZrM6D7JOxj4eNy0RE5GwalU6efPJJVFRU4JNPPoGvL0+NtBTRphWX2bhMRETOpVGB58iRI7h8+TJCQkJsXQ81IeMprUs5xdBW6uHu6iJyRURERM2jUae0QkNDIZWy/aelaeXjAV9PV1QZBFzKKRa7HCIiombTqNTy5JNP4o033kBFRYWt66EmVN24zNNaRETkfBp1Suv7779HUlISfvrpJ4SHh5uttgwAiYmJNimObK9bmAr7k/PZuExERE6lUYFnxowZtq6DmklMzQzPuUwGHiIich6NCjwvv/yyjcug5mJsXL6QVYxKvQGuLuzFIiIix9egwFNSUmLVOC8vr0YVQ02vjZ8nvN1lKNZW4VJOMbrVrM1DRETkyBoUeLy9va0aJwhCo4qhpieRSBAdpsLhKwU4l6Fh4CEiIqfQoMCzdu3apqqDmlF0KyUOXylAQoYaU/qGi10OERFRk2tQ4HnwwQebqg5qRqZL09m4TEREToIdq07IGHiSsjSo0htEroaIiKjpMfA4oXb+CijcXKCtNCAlr1TscoiIiJocA48TkkolpmblRC5ASEREToCBx0l1q1mPhysuExGRM2DgcVJccZmIiJwJA4+TijYFHg0MBq6bREREjq1Rt5awpeLiYvzwww+4cOECZs2ahQ4dOpjtX7t2LQ4ePGi2LTQ0FK+99prZtpycHKxatQo5OTmIiYlBfHw8ZDLR357dah+ggLurFGUVelzJL0WHIK6OTUREjkvUGZ6vvvoKnTt3xp49e/DJJ5/g+vXrdcbs2rULe/fuRUREhOnRqlUrszHJycmIiYnBtm3b4OrqigULFmD06NHQ6/XN9VZaHJmLFF1Dq/t4eFqLiIgcnahTIH379sXFixehVquxZs0ai+M6dOhwyxuWvvbaa4iKisJvv/0GqVSKp59+Gh06dMCqVavw6KOPNkHljiG6lQon04qQcF2NiXe1uv0TiIiIWihRZ3h69Ohh1f25UlJS8Prrr+ODDz7AoUOHzPZVVlZi69at+Nvf/gaptPrttGnTBkOHDsWGDRuaomyHwRWXiYjIWdh907JEIoGfnx/c3d1x5coVjBgxAi+88IJpf1paGnQ6HSIjI82eFxkZieTkZIvH1el00Gg0Zg9nE12zFs+5DDYuExGRY7P7rt65c+eibdu2pj8//PDDGD58OCZOnIiRI0eirKwMQN07uSuVStO++ixatAgLFy5smqJbiI7BXnCTSVGsq0LajTJEBCjELomIiKhJ2P0MT+2wAwDDhg1DeHg4Dhw4AOBm0CkqKjIbV1hYeMvTZfPmzYNarTY90tPTbVt4C+DqIkWXkOrPiKe1iIjIkdl94KlPRUUFKisrAVT363h5eeHChQtmYy5cuICuXbtaPIZcLodSqTR7OKNuxj6eDOc7pUdERM7DrgNPVVUV9u3bZ7bNuNbOqFGjAABSqRQPPPAAvvvuO2i1WgDA2bNncfDgQUyZMqXZa25ponlPLSIicgKi9vAcO3YMq1atQklJCQDgs88+w4YNGzB69GiMHj0aEokE77//PubNm4du3bohLS0Nf/zxB9555x3ExsaajvOvf/0LsbGx6Nu3L3r27ImtW7di2rRpmDhxolhvrcWIqXWlliAIkEgkIldERERkexJBEES7POf8+fPYsWNHne39+/dH//79TX8+efIkTp06BV9fX/Tr1w+tW7eu85zy8nL89ttvppWWBw8e3KBaNBoNVCoV1Gq1U53e0lXpEb1gOyr1Avb/cxjC/TzFLomIiMhq1n5/ixp47ImzBh4AuO/T/TiXqcHyab0wOjpU7HKIiIisZu33t1338FDzuNnHw8ZlIiJyTAw8hOhW1Yk4gY3LRETkoBh46OYtJjKqG5eJiIgcDQMPoUuoEi5SCQpKK5Ct0YpdDhERkc0x8BDcXV3QMcgLAPt4iIjIMTHwEACgGxcgJCIiB8bAQwBuNi4z8BARkSNi4CEA5isuExERORoGHgJQ3bgskQA5Gh1yi9m4TEREjoWBhwAACrkMkYHVjcvn2LhMREQOhoGHTKLD2MdDRESOiYGHTIwLEHLFZSIicjQMPGRiDDznMnlKi4iIHAsDD5l0rTmllVFUjhulFSJXQ0REZDsMPGSidHdFhL8nAPbxEBGRY2HgITPRXI+HiIgcEAMPmal953QiIiJHwcBDZkwrLnMtHiIiciAMPGSmW03jctqNMqjLKkWuhoiIyDYYeMiMj6cbWvt6AADOsY+HiIgcBAMP1cEbiRIRkaNh4KE6bq64zD4eIiJyDAw8VIdpxWVeqUVERA6CgYfqMDYuX8kvRbGWjctERNTyMfBQHQFecoSq3AEA53lfLSIicgAMPFSvmysuM/AQEVHLx8BD9YoO44rLRETkOBh4qF7Rrar7eBh4iIjIETDwUL2Ma/Gk5JWgrKJK5GqIiIjuDAMP1StI6Y5AbzkMApCUxT4eIiJq2Rh4yCLeSJSIiBwFAw9ZFF2zHk8C+3iIiKiFY+Ahi7q14pVaRETkGBh4yCLjKa3k3BJoK/UiV0NERNR4DDxkUajKHX4KN+gNAi5kF4tdDhERUaMx8JBFEonk5orLPK1FREQtGAMP3ZKxcflcJgMPERG1XAw8dEvGGR5eqUVERC2ZTOwC9Ho9fvvtN1y4cAHx8fEIDw+vM6asrAxbtmxBTk4OYmJiEBsb26gx1HDGxuWL2cWoqDLATcaMTERELY+o317r1q1Dhw4dsHjxYsyZMwcpKSl1xmRlZaFHjx547733cOLECTz00EOYNm1ag8dQ47T29YDKwxWVegGXcti4TERELZOoMzyBgYHYu3cvXFxc6p3ZAYDXXnsN3t7eOHz4MORyORITE9GjRw88+OCDuP/++60eQ40jkUjQLcwbh1JuYOWRa5h4Vyv0a+cHF6lE7NKIiIisJuoMT2xsLNq2bWtxv16vx/r16/H4449DLpcDAKKjozF48GCsWbPG6jHUeNsSs3Amvbp/Z/XxdExdcQSDP9iNbYlZIldGRERkPbtuyEhPT0dpaSk6d+5stj0qKgpJSUlWj6mPTqeDRqMxe5C5bYlZmLnyJEorzBcdzFZrMXPlSYYeIiJqMew68BQXV/eM+Pj4mG338fEx7bNmTH0WLVoElUplelg6peas9AYBCzedh1DPPuO2hZvOQ2+obwQREZF9sevA4+npCQB1Zl/UajUUCoXVY+ozb948qNVq0yM9Pd2Wpbd4x1JvIEuttbhfAJCl1uJY6o3mK4qIiKiRRL8s/Vbatm0LuVxe5+qtlJQUdOzY0eox9ZHL5aaeH6ort9hy2GnMOCIiIjHZ9QyPTCbDfffdhx9++AEGgwEAcPXqVezbtw+TJk2yegw1XJC3u03HERERiUnUGZ5z587ht99+g1pdfRXQTz/9hD///BMDBw7EwIEDAQCLFy/GwIEDMWrUKPTr1w+rV6/GsGHD8PDDD5uOY80Yaph+7fwQqnJHtlpbbx8PALhIJfBwdWnWuoiIiBpD1Bme8vJyZGdno7y8HP/4xz+gUCiQnZ2NkpIS05jIyEgkJiZiwoQJkEgkeP/997F161a4uLg0aAw1jItUggXjuwIALK24ozcIeOjLQ/j2YCoEgc3LRERkvyQCv6kAVDc9q1QqqNVqKJVKscuxG9sSs7Bw03mzBuZQlTtmj+qMHeezsf1cDgAgrmswPnywO3w83cQqlYiInJC1398MPDUYeCzTGwQcS72B3GItgrzdTSstC4KA/x2+hve2JKFCb0ArHw98OrUnerf1FbtkIiJyEgw8DcTA03iJGWrMWnUSVwvK4CKVYPaoznjmnvaQ8vYTRETUxKz9/rbrq7SoZYhupcKmFwZjfI8w6A0CPth2AU98dxz5JTqxSyMiIgLAwEM24u3uik8fvgv/mhwDuUyKPy7lYewn+3E4pUDs0oiIiBh4yHYkEgke7tcGv84ajA5BXsgt1uGRr45gyc5LvAUFERGJioGHbK5ziDd+nTUID/VuDYMALNmZjGlfHUWOhqsyExGROBh4qEl4usnw4UM98HF8D3i6ueDwlQKM/WQ/9l3KE7s0IiJyQgw81KQm9WyNTS8MRpdQJQpKK/D4N8fwwbYLqNQbxC6NiIicCAMPNbnIQC/88txAPNq/LQBg2d4UPPzfI8goKhe5MiIichYMPNQs3F1d8M790fjikV7wlstw4lohxn6yH7+fzxG7NCIicgIMPNSsxsaEYsuLQ9C9tQrq8ko8/b8/8fam86io4ikuIiJqOgw81Oza+Hti3bMDMX1wOwDANwdT8eDyQ7hWUCpyZURE5KgYeEgUbjIp5o/rihWP9YHKwxVnr6sx7tMD2Hw2U+zSiIjIATHwkKjiugZj60tD0LutL4p1VZi16hTe+CUB2kq92KUREZEDYeAh0bXy8cDqGf3x3NBIAMAPR9Nw/+cHcTm3ROTKiIjIUTDwkF1wdZHin6Oj8H9P9oO/wg0Xsosx4bMDWH/yutilERGRA2DgIbsS2ykQv700BAPa+6OsQo9X15zB7LVnUFZRJXZpRETUgjHwkN0JUrpj5VN345WRnSCVAOtOXMf4pQdwIVsjdmlERNRCMfCQXXKRSvDSyI744an+CPKWIyWvFBM/O4gfj6VBEHjndSIiahgGHrJrAyL98dtLQxDbKRC6KgPmrU/Ai6tPo1hbKXZpRETUgjDwkN3z95Lj2yf6Yu6YKLhIJdh0JhPjlh5AwnW12KUREVELwcBDLYJUKsGzsZFY88wAtPLxwLWCMkxedhDfHkzlKS4iIrotBh5qUXq39cWWFwdjVNdgVOoFLNx0Hs98fwJFZRVil0ZERHaMgYdaHB9PN3z5aG+8Nb4r3Fyk2HE+B/d9egAnrhWKXRoREdkpBh5qkSQSCZ4Y1A4/zxyItv6eyCgqx5QvD2P5vhQYDDzFRURE5hh4qEWLaa3C5hcGY1z3UOgNAv712wX8/bvjKCjRiV0aERHZEQYeavG83V2xdGpPLJocA7lMin2X8jD20/04cqVA7NKIiMhOMPCQQ5BIJJjarw02zhqEyEAFcjQ6/G3FEXyyMxn6mlNceoOAwykF2Hg6A4dTCkzbiYjI8UkEXtMLANBoNFCpVFCr1VAqlWKXQ3egrKIK/2/jOaw7UX3j0QHt/XH/XWFYsisZWWqtaVyoyh0LxnfF6OhQsUolIqI7ZO33NwNPDQYex/PzieuYvzERZRX6evdLan4um9aLoYeIqIWy9vubp7TIYT3QuzV+eW4QZFJJvfuNSX/hpvM8vUVE5OAYeMih3SitQNUtwowAIEutxbHUG81XFBERNTsGHnJoucXa2w8CcD6T9+UiInJkMrELIGpKQd7uVo17Z0sSfjiWhhFRQRgeFYw+Eb5wdeG/B4iIHAUDDzm0fu38EKpyR7ZaC0snttxkUuj1BlzJK8WVvFSs2J8KpbsMsZ2DMCIqCEM7B8LH061Z6yYiItviVVo1eJWW49qWmIWZK08CgFnoqX2V1sAOAdh/KR+7LuRgz4VcFJZVmsZJJUCftn4Y3iUII7sEITLQCxJJ/Y3QRETUvHhZegMx8Di2bYlZWLjpvFXr8OgNAk6nF2JXUi52JeXiYk6x2f42fp4YHhWEEV2CcHc7f7jJeOqLiEgsDDwNxMDj+PQGAcdSbyC3WIsgb3f0a+cHFwuXrNeWfqMMey7mYmdSLo6kFKBCbzDt85LLMKRjAIZHBWFYVBACvORN+RaIiOgvHCbwnDp1CikpKWbbVCoV4uLizLYJgoA///wTOTk5iI6ORkRERINeh4GHrFGqq8KBy/nYnZSLXRdykV/rJqUSCXBXuA9GRAVhRJdgRIV489QXEVETc5jA8+yzz2Lz5s3o37+/aVubNm3w0Ucfmf6s0WgwduxYpKSkICoqCseOHcMrr7yCd9991+rXYeChhjIYBCRkqLHrQi52JeXgXKbGbH+Yyh3Du1SHnwHt/eHu6iJSpUREjsuhAk9+fj7WrVtnccyLL76I3377DcePH4ePjw/27duHoUOHYteuXRg+fLhVr8PAQ3cqW63F7gu52H0hBwcu50NbefPUl4erCwZ1CMDILtWnvoKV1l0uT0REt2bt93eLuCxdrVZj69atUKlUiImJMXtDgiBg5cqV+Oc//wkfHx8AQGxsLPr27YuVK1daHXiI7lSIyh1/u7sN/nZ3G5RX6HH4Sj52JeVi94VcZKm12JmUg51JOQCAmFYqjOgShBFRwegWpoTUil4iIiJqvBYReE6cOIElS5YgIyMDmZmZ+PTTT/Hoo48CAK5fv47CwkJ0797d7Dndu3fH6dOnLR5Tp9NBp7vZf6HRaCyOJWooDzcXDI8KxvCoYAiCgPNZGuxOysXOC7k4k16EhAw1EjLUWLIzGUHecozoUr3g4aAO/vB0u/V/lo1tviYicmZ2H3imTJmCjz76CJ6engCAf//735g+fTp69uyJ6OhoqNXVtwTw9fU1e56/vz+KioosHnfRokVYuHBhk9VNZCSRSNAtTIVuYSq8MKIj8op12HOxuu9nf3I+cot1+PFYOn48lg43mRQDI/0xokswhkcFoZWPh9mxGnJ5PRER3WT3PTx/JQgCAgMD8dprr2HOnDlITk5Gp06dsHPnTowYMcI07vnnn8e+ffuQmJhY73Hqm+EJDw9nDw81K12VHkev3MCupBzsupCL64XlZvujQrwxskswhncJQnaRFs+vOllnxejaCygy9BCRs3GoHp7aJBIJvL29kZubCwAIDw+HTCZDWlqa2bi0tDS0b9/e4nHkcjnkcq6ZQuKSy1xwT6dA3NMpEG9NEJCcW1Kz4GEOTqYV4kJ2MS5kF+OzPZchlaDe22MIqA49CzedR1zXEJ7eIiKqh10vEWswGJCfn2+27dSpU7h27Rr69OkDAHB3d8ewYcPMruIqKCjArl27MGbMmGatl+hOSCQSdAr2xsyhkVg3cyD+fDMOH8f3wH3dQ+HhKoXhFnOxAoAstRbHUm80W71ERC2JXZ/SqqysRExMDCZMmIBu3bohLS0Nn3zyCfr27YvNmzfDxaV6XZOTJ09iyJAhmDJlCgYMGIAVK1agsrISR48etXoWh5elkz1bf/I6Xl1z5rbjvN1liA5ToUOQFzoEeSEysPpnsFLORRCJyCE5zDo8xcXF+Pbbb3Hq1Cn4+vpiyJAhmDRpUp1xFy5cwH//+1/k5OQgJiYGzz//PLy9va1+HQYesmeHUwowdcWRRj/fWy5D+yAvdKgJQMZHuK8HZC52PdFLRHRLDhN4mgsDD9kzvUHA4A92I1utrbePRwIgWCnH54/0Rmp+KS7nluBybglS8kpwraDU4ukwNxcp2gUoamaDFIisNTPElaGJqCVw2KZlImfkIpVgwfiumLnyJCQwb142nqh6a0I39G7ri95tzZdo0FXpca2gzBSCjI8r+SXQVhpwMae4zh3hJRKgta9HnRmhDoHeUHm62ux9cU0hImounOGpwRkeaglsuQ6PwSAgo6jcPAjlVf9Ul1dafF6AlxwdghSm/iDjI0Tp3qA+Ia4pRES2wFNaDcTAQy1FU8+KCIKAgtIKsyCUUhOEaoeTv/KSy8xOixlnh9r4edbpE9qWmIWZK7mmEBHdOQaeBmLgIbq9El0VUmrNBqXU/LxWUAa9hUYhNxcpIgI8Tb1B7QMUeG9rEvJLKuodL0H1fckOvDacp7eI6LbYw0NENucll6FHuA96hPuYba+oMuBaQWmdU2MpedV9QpdySnApp8Sq16i9ptCASH/bvwkickqc4anBGR4i2zP1CdXMBqXkleDolRu4kl962+cGK+WIaeWD9oEKRPgrEBHgiXYBigb3ChGRY+MprQZi4CFqHne6ppCHqwva+leHn4gABdrVPCL8FQjwcmMYInIyPKVFRHapXzs/hKrcb7mmUKC3HIsf6I60wjKk5pciNb8UV/NLkV5YjvJKvekeY3/lJZfVzAR5oZ2/JyJqQlH7AAV8PN2a/L0Rkf1i4CGiZmXNmkJvT+yGoVFBdZ5bqTfgemE5UvNLkJpfhqv5pbhaUIoreaXIVJejRFeFxAwNEjM0dZ7r4+mKCP+bs0HtAhVoV3OqzNv9ztYW4npCRPaPp7Rq8JQWUfOy9To82ko90m/UmhEqMM4MlSFbY/lyegAI8HIzBaGIWqfIIgI84el2638Xcj0hInGxh6eBGHiIml9zzYyUVVThan6ZKQQZT5FdLSi1eHm8UYjS3dQwbZodClCgjb8n9lzI5XpCRCJj4GkgBh4i56TRVuJq/s3ZoNqh6FYrTgOAVAKL9ynjekJEzYOBp4EYeIjorwpLK5BaUGoKRMZTZVfzy1Ciq7LqGJGBCnQK9kaIyh0hSnfTz1CVB4KUct6klegO8SotIqI75Ktwg6/CDb3amN+QVRAErDx6DfM3nLvtMVLySpGSZ3ndIT+FG4KV7ghVuZt+GoNRqModwSp3eMtlzXK5PZuvyZEx8BARNZBEIkGHQG+rxr4ysiOUHq7I1miRra551PyuqzLgRmkFbpRWICmr7pVlRgo3FwSr6gtFHqZw5K9wg/QOwgmbr8nRMfAQETWCNesJhajcMWt4x3pnSQRBQFFZ5c0gpNEiS61FjlqLLE3NT3U5NNoqlFbocSWv+vJ7S1xdJAjyvjkrFGo8fVZrxijI2x1uMmmd51q6mWu2WouZK0+y+ZocAgMPEVEjWLOe0ILxXS2eEpJIJKZTZl1CLfcdlFVUmc0KGX9mqbXIqQlJ+SU6VOqrb+ORUVR+y7oDvORmM0VBSjm+2p9ab2gTat7Lwk3nEdc1hKe3qEVj03INNi0TUWPYw6mgSr0BucW6v5wyK0e2RlfzU4sctQ4VekOjX+PebsHoFqaCr6crfBVu8POsDmt+Cjf4eLpCLrOf5mv2IjkXXqXVQAw8RNRYLeEL1mAQUFhWgay/9BEdu3oDx1Jv3PHxveQy+Cpc4efpBh/P6iDk6+kGP0XdgOTrWR2SXF3qnl67U/YQQKl5MfA0EAMPETkja2/mOrFHGDzlMhSWVuBGWQUKSytQWFaBwrJK6C0tRnQb3u6yWsGo/oBk2lYTpG4VJC31IrXUhSBbQpC2B7wsnYiIbsva5uuP4u+q98vWYBBQrK3CjbLqq82Kan4WllXgRmmlWUAy/iwqr4QgAMXaKhRrq3CtoMyqWiUSQOXhWm8YUnm64st9VxymF4kzVbbHGZ4anOEhImdlnBkB6m++tvXMiN4gQFNeeTMI1Q5IdYJTJW6UVtx21WtrBSvl8FPIoXBzgadcVv3TTQZPNxd4yl2gqPldIa/Z5iYzH1vrOfVd8WYLjjZT1dR4SquBGHiIyJnZ+4xCld6AovJKs4BkDEOFpRU4c70Ix68WNmtNMqnELBzVDkmebjXhSX7zp6erMTDJzMJV7efKZS6I/XCP2d9DbS3xliVNfWqOgaeBGHiIyNm15J4Ra3uRFk7oinYBXiirqEKpTo+ySj3KdNVrHZl+VlShrOZnqc78Z1mFHrqqxl/tZivje4Shc7AXPN1k8JLXBKiaMKWoCVMKefXvHq4uzbJSd32aI0gz8DQQAw8RUculNwgY/MHu2/Yi2WJmpEpvqAlKepRWVKGsVhgy/rm0vtBUE6qqt9cd29jm79uRSFBvEPrr755yGbzkLjdDlJtLTZi6uV1Rc0pPZsUVds11ao5Ny0RE5DTudCHIhpC5SKF0kULp7nrHxzISBAEVegP+uJiHp78/cdvxY6NDoPJ0RYlOj1JdVfWjJkCV6G6GL0EABAEo0VXV3PBWZ5N65TLpzZklU3CqDkMKuQwerlKsP5VhV03kDDxEROQQRkeHYtm0XnVOoYTYUS+SJRKJBHKZC4Z3Cbbqqrmlf+t126BgMAjQVlUHoNJawaiswhiKqlCiq551Kqmo2VcrMBnHlNbMQpXqqlCpr65KV2WArqoCBZbvdnJLAoAstRbHUm9gQKR/4w7SQAw8RETkMEZHhyKua0iL7UWy5UyVVCqpaaCWAdbd6/a2KqoMKK2ZLTIPRbWDkR6n0gqx43zObY+XW1x/c3ZTYOAhIiKH4iKVNNusQVOw55kqN5kUbrLqdZBu5XBKgVWBJ8jb3Val3RYDDxERkZ1p6TNV1i5o2a+dX7PVxMBDRERkh1ryTFVzNpFbq2mWiSQiIiKnZjw1F6IyP20VonIXZbVozvAQERFRk7CnU3MMPERERNRk7OXUHE9pERERkcNj4CEiIiKHx8BDREREDo+Bh4iIiBweAw8RERE5PAYeIiIicngMPEREROTwGHiIiIjI4XHhwRqCUH2nD41GI3IlREREZC3j97bxe9wSBp4axcXFAIDw8HCRKyEiIqKGKi4uhkqlsrhfItwuEjkJg8GAzMxMeHt7QyJp/nt82DuNRoPw8HCkp6dDqVSKXY7T49+H/eHfiX3h34d9acq/D0EQUFxcjLCwMEilljt1OMNTQyqVonXr1mKXYfeUSiX/52FH+Pdhf/h3Yl/492Ffmurv41YzO0ZsWiYiIiKHx8BDREREDo+Bh6wil8uxYMECyOVysUsh8O/DHvHvxL7w78O+2MPfB5uWiYiIyOFxhoeIiIgcHgMPEREROTwGHiIiInJ4DDx0WxUVFUhISEBqaioMBoPY5VCNsrIyHDhwAJcuXRK7FAJw9epVJCQkQK/Xi12K0ysqKsKpU6dw8eJFVFZWil2O01Gr1Th48CCysrIsjsnLy8Px48eRm5vbbHUx8JBF5eXlmDNnDkJDQ/HII49g0KBB6Nq1K44cOSJ2aQTg2WefRWxsLN5++22xS3FqFy9eRL9+/dCnTx88+eST6NatG/8bEYkgCHjppZcQFhaGJ598EqNGjUJERAS2bdsmdmlO4erVq5gxYwaioqIQGxuLn3/+ud5xc+bMQXh4OJ544gm0adMGL7744m3vg2ULDDxkUWFhIYKDg5GWloazZ88iPT0dgwYNwsSJE/mvJpF9//33uHTpEoYMGSJ2KU5NrVZj5MiR6Ny5MzIzM3H8+HHs3LmzWf/VSjdt3rwZn376Kfbt24dTp07h6tWrmDhxIh599NFm+UJ1dhcvXkSfPn2QnJwMLy+vesf88MMP+Pzzz3Ho0CGcO3cOx44dw9dff41vv/22yetj4CGLwsLCMHv2bCgUCgCAi4sLZsyYgdzcXCQnJ4tcnfNKTk7GP//5T6xcuRIyGe8OI6Yvv/wSRUVF+OKLL+Dm5gYAaN26NSZMmCByZc4pLy8PcrkcvXr1AgBIJBIMHDgQRUVF/EdaM7j33nsxY8YMi2EHAL755hvcd999pr+j7t27Y8KECfjmm2+avD4GHmqQ48ePw9XVFW3atBG7FKdUUVGB+Ph4vPfee+jQoYPY5Ti9Xbt2ITY2Fp6enjh9+jQuX77MHh4RPfTQQ4iJicETTzyBHTt2YPXq1XjnnXfw7rvvmgIpievUqVPo3bu32bZ+/frh1KlTTf7a/OchWS05ORnz58/HK6+8cssET01nzpw5aNeuHZ588kmxSyEAmZmZCA8Px1133QWJRIKCggJ4eHhg5cqV6N+/v9jlOR1vb2+88MILmD17Ns6ePYvCwkK0adMG999/v9ilEap7rIqKiuDv72+23d/fH2VlZdDpdE26EjNneMgq169fx7333ovY2Fi89957YpfjlA4ePIgVK1bg8ccfx4EDB3DgwAGo1Wrk5eXhwIEDnLIXgaurK7Zv346lS5fi7NmzSEtLw6BBg/Dggw/yikYR/PTTT5gxYwa2bt2KM2fO4Nq1axgwYACGDh2K4uJisctzehKJBDKZDFqt1mx7eXk5gOr/npoSAw/d1vXr1zF06FBER0djzZo17BsRiVarRa9evbB48WLMnTsXc+fORXJyMk6dOoW5c+fyf+giiIiIQFRUFIYOHQqgus/tqaeeQkZGBq5cuSJucU5o8+bNuPvuu9GnTx8A1V+wzz33HLKzs3H8+HGRqyMAaNOmDTIyMsy2ZWRkoHXr1pBKmzaSMPDQLWVkZGDYsGHo0qUL1q1bx/PgIhoxYoRpZsf46NOnD0aNGoUDBw7Az89P7BKdzr333ou8vDxUVFSYtl2/fh0AEBAQIFZZTiswMBCZmZlms2vp6emmfSS+uLg4bN682XTVnCAI+PXXXxEXF9fkr82bh5JFhYWFpj6EZcuWmYWdmJgYqFQqsUqjGiNHjkRISAhWrlwpdilOSafToW/fvoiMjMSMGTOQk5ODN954A+PHj8fy5cvFLs/pnD9/Hn369MH999+PRx99FDdu3MBbb72F8PBw7Ny5s8lnEJxdSUkJTp8+DQAYM2YMnn76aUyePBkBAQGIiooCUL1WT69evTB27FjEx8fj559/xi+//IITJ040+YUYDDxk0cWLFzF9+vR69y1ZssQ0bUzieeWVV+Dn54f58+eLXYrTKiwsxIcffojjx4/D19cXY8aMweOPP84vV5FcunQJn332GS5dugSFQoFBgwZh5syZ8PDwELs0h2fpO2PYsGF45513TH++dOkSPvzwQ6SkpKBdu3aYPXs2unTp0uT1MfAQERGRw+M/QYiIiMjhMfAQERGRw2PgISIiIofHwENEREQOj4GHiIiIHB4DDxERETk8Bh4iIiJyeAw8RNRkSktLsXr1apSUlIhdSh3Jycn45ZdfsH379kYfo6KiAqtXr0ZRUZHtCiOiJsHAQ+SgBEHA6tWrsX79+jr7jh49iv379zd5DXl5eZg6dSqys7Ob/LUa4ptvvkHfvn2xcuVK7Nmz55ZjCwsLsXPnTmzcuBEJCQmoqqoy7dNoNJg6dSquXr1qk7q0Wi1Wr14NtVptk+MR0U287TWRg9Lr9Zg6dSoAYNOmTRg3bpxp37Jly5Cfn48hQ4aIVZ6oVqxYgddeew3z5s2zOEar1WL27Nn45ptv0LNnTwQFBSE1NRXl5eVYvHgxJk6caPO6ioqKMHXqVCQkJPBedUQ2xhkeIgfXvn17zJ07F3q9vt79hYWFWL16NSorK03bqqqqsHr1ahQUFAAwPzV1+fJlbNq0CWfOnDGNP3v2LDZu3IjLly9brOPSpUvYtGkTEhIS6t2v0Wiwfft2bN++HTk5OWb7ar9+YmIi1q9fj2vXrll8rezsbPz666/Yvn07iouLTdsrKyuxevVqpKamIiUlBatXr0ZSUlK9x5g2bRp+/fVX/Pnnnzh48CB++eUXnD59Gjt37oSlO/JY81ka69i/fz+2bNliuru6IAjYuHEjAGDbtm1YvXo1du3adcefT32vReSUBCJySJWVlQIAYdmyZYJSqRS+/vpr077HH39cuO+++wRBEITjx48LAITCwkLT/uLiYgGAcPjwYUEQBCE1NVUAIMTGxgoxMTHCmDFjBFdXV+HVV18Vpk6dKvTo0UMYPXq0IJfLhf/7v/8zHcf4vDFjxggdOnQQRo0aJXh6egovvfSSWa3r1q0TfH19hXvuuUcYPXq0oFKphM8++6zOccaNGyd07txZeOihh4T9+/fX+76XLl0qeHh4CEOHDhV69uwp+Pn5CXv27BEEQRBKS0uF+Ph4wcvLS+jTp48QHx8vbNy4sc4xDh8+LAAQ1qxZc8vPOC8vTwAgnDp1yurPMj09XWjfvr0QHR0tTJgwQWjfvr2wcOFCQa/XCxMnThQACKNHjxbi4+OFBQsW3NHnY+m1iJwRAw+RgzIGnrVr1wrvvPOO0Lp1a6GsrEwQhMYHnqeeekowGAyCIAjCsmXLBADCrFmzTM/78MMPhfDwcNOfjc8bOXKkUFFRIQiCIBw9elSQSqXCH3/8IQiCIFy5ckVQKBTC3r17Tc87fvy44O7uLiQlJZkdZ8qUKYJer7f4npOTkwVXV1dh9erVpm0vvPCCEBERIWi1WtO2yMhIYdmyZRaP89ZbbwlSqVTQ6XQWxwhC4wLPW2+9JQwcONC0X6/XCxs2bBAEQRCysrIEAEJCQoJp/518Prd6LSJnw1NaRE7g1VdfhV6vx6effnpHx5kxYwYkEgkAYMCAAaZtRgMGDEB6ejrKy8vNnvfyyy/D1dUVANCvXz8MHToUa9asAQD8+OOP8Pf3R15eHtauXYs1a9bgypUr8PPzq9NY/fzzz0Mqtfy/rZ9//hnh4eGIj483bXvjjTdw9epVHD161Or3mZ2djZCQELi5uVn9HGt5eHigoKAAGRkZAACpVHrLfqA7+Xwa+lpEjoxNy0ROwNPTEwsWLMDcuXPx9NNPN/o4vr6+pt/lcrnFbTqdDh4eHqbtERERZsdp166dqcfk6tWrqKiowLp168zGDBkyBAEBAWbbQkNDb1nftWvX0L59e7NtwcHBUCgUt+z5+Stvb2/cuHEDgiCYAp6tzJw5E6dPn0bHjh3RtWtXxMXFYdasWWjVqlW94+/k82noaxE5MgYeIicxffp0fPzxx3jvvffMthtnBAwGg2mbVqu16WsXFhbW+bPxy1qpVMLX1xerV6++7XFuFz4CAgLqzOTodDqUlZXVCQe30q9fP2i1Wpw5cwZ33XWX1c+z5rP09vbGqlWrUFpaioMHD2Lp0qXo06ePxYbvO/l8bvVaCoXC6vdF5Ah4SovISchkMrz33nv4/PPPzWY7jP/ar/2Fe7u1aRpqw4YNpt/VajV27dqFQYMGAQBGjx6NpKQk7Nu3z+w5xcXFZldYWWPw4ME4c+YMUlJSTNvWrVsHd3d39OrVy+rjTJgwAZGRkZg9e7bZujtG6enp9T7Pms/SeHpJoVBg1KhR+PTTT5GdnY1r167By8sLgHlIupPP51avReRsOMND5EQeeOAB/Pvf/8bevXtx3333Aag+5TNq1ChMnz4dL774IrKysvD999/b9HW///57VFVVISoqCitWrEB4eDgee+wxAMDIkSMxY8YMjBs3Di+88AIiIyNx8eJF/PLLL9ixYwe8vb2tfp1Ro0Zh7NixiIuLw8svvwy1Wo0PPvgA8+fPR3BwsNXHcXNzw6+//or77rsPvXv3xqOPPorAwEBcvXoV27dvR1xcHBYuXFjnedZ8lsuWLcPhw4cxduxY+Pj44IcffkD37t3RqVMnyGQydO7cGR988AEmTZqE4ODgO/p8bvVaRM6GMzxEDkoqlSI+Ph7h4eFm2z/++GPEx8fjnnvuMW1bv349pk2bhiNHjsDV1RV79+5FfHy86TSQQqFAfHy82ZerUqlEfHw8PD09Tdv8/PwQHx9vavY1Pu+PP/5AWFgYjh07hokTJ2L//v2mJmYA+PLLL7Fu3TqUlJTg0KFDCA4OxuHDh9GuXTuLr2/Jzz//jDfeeAOnT59GZmYmfvrppzoLDI4bNw4dOnS45XG6du2KpKQkzJ49G6mpqdi7dy8kEgk++eQTU9iRy+WIj48362O63Wf57rvvYv78+cjKysKRI0cwadIk7N+/HzJZ9b8/N2/ejPbt22Pr1q2mpuTGfj63ey0iZyIRBAsraBERERE5CM7wEBERkcNj4CEiIiKHx8BDREREDo+Bh4iIiBweAw8RERE5PAYeIiIicngMPEREROTwGHiIiIjI4THwEBERkcNj4CEiIiKHx8BDREREDo+Bh4iIiBze/wfXnNEuI3M46wAAAABJRU5ErkJggg=="/>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>b. From your elbow curve code, explain the for loop and the range() built-in function and how they work (review of Python for loop)</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>The for loop runs 10 times for 10 clusters. Each round will create one cluster and group the observations and the list it in the group of inertias. The range() built-in function will display the sequence on an x-axis.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>c. Explain what the within-cluster sum of squares is.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>It measures how tightly a cluster's points are to their centroid.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>d. From your elbow curve code,  copy and paste <strong>one line</strong> of the code that is used for <strong>initializing an object of our K-means clustering model</strong>.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>kmeans=KMeans(n_clusters=k, n_init=10,random_state=0)</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>e. From your elbow curve code, copy and paste the <strong>one line</strong> of the code that is used for <strong>using an object to apply our K-means clustering model to our dataset: scaled_data</strong>.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>kmeans.fit(scaled_data)</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>f. Based on your elbow curve output and using your expertise and the scatter plot above, what is the optimal number of clusters? Explain the reason.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>3 clusters, this is because this is where the bend of the curve is.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 6:</strong></p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>a. Explain K-means clustering in your own words? What does it do and how does it work?</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>K-means clustering is an unsupervised method of grouping different segments together based off similarity in their features. You pick a number of clusters, then the algorithms chooses where the centroids are, and then the data points closest to a specific cluster will join that cluster.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>b. Explain what centroids are. In total, how many centroids do your clusters have?</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>Centroids are centers of clusters where data points are assigned to in the clustering process. There are 10 centroids.</p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 7:</strong></p>
<p>a. Do K-means clustering</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [25]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">kmeans</span><span class="o">=</span><span class="n">KMeans</span><span class="p">(</span><span class="n">n_clusters</span><span class="o">=</span><span class="mi">3</span><span class="p">,</span><span class="n">n_init</span><span class="o">=</span><span class="mi">10</span><span class="p">,</span><span class="n">random_state</span><span class="o">=</span><span class="mi">0</span><span class="p">)</span>
<span class="n">df</span><span class="p">[</span><span class="s1">'clusters'</span><span class="p">]</span><span class="o">=</span><span class="n">kmeans</span><span class="o">.</span><span class="n">fit_predict</span><span class="p">(</span><span class="n">scaled_data</span><span class="p">)</span>
<span class="n">df</span><span class="o">.</span><span class="n">head</span><span class="p">()</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child jp-OutputArea-executeResult">
<div class="jp-OutputPrompt jp-OutputArea-prompt">Out[25]:</div>
<div class="jp-RenderedHTMLCommon jp-RenderedHTML jp-OutputArea-output jp-OutputArea-executeResult" data-mime-type="text/html" tabindex="0">
<div>
<style scoped="">
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
<thead>
<tr style="text-align: right;">
<th></th>
<th>Alcohol</th>
<th>Malic_Acid</th>
<th>Ash</th>
<th>Ash_Alcanity</th>
<th>Magnesium</th>
<th>Phenols</th>
<th>Flavanoids</th>
<th>Nonflavanoid_Phenols</th>
<th>Proanthocyanins</th>
<th>Color_Intensity</th>
<th>Hue</th>
<th>OD280</th>
<th>Proline</th>
<th>clusters</th>
</tr>
</thead>
<tbody>
<tr>
<th>0</th>
<td>12.37</td>
<td>1.07</td>
<td>2.10</td>
<td>18.5</td>
<td>88</td>
<td>3.52</td>
<td>3.75</td>
<td>0.24</td>
<td>1.95</td>
<td>4.50</td>
<td>1.04</td>
<td>2.77</td>
<td>660</td>
<td>1</td>
</tr>
<tr>
<th>1</th>
<td>13.82</td>
<td>1.75</td>
<td>2.42</td>
<td>14.0</td>
<td>111</td>
<td>3.88</td>
<td>3.74</td>
<td>0.32</td>
<td>1.87</td>
<td>7.05</td>
<td>1.01</td>
<td>3.26</td>
<td>1190</td>
<td>1</td>
</tr>
<tr>
<th>2</th>
<td>14.75</td>
<td>1.73</td>
<td>2.39</td>
<td>11.4</td>
<td>91</td>
<td>3.10</td>
<td>3.69</td>
<td>0.43</td>
<td>2.81</td>
<td>5.40</td>
<td>1.25</td>
<td>2.73</td>
<td>1150</td>
<td>1</td>
</tr>
<tr>
<th>3</th>
<td>13.72</td>
<td>1.43</td>
<td>2.50</td>
<td>16.7</td>
<td>108</td>
<td>3.40</td>
<td>3.67</td>
<td>0.19</td>
<td>2.04</td>
<td>6.80</td>
<td>0.89</td>
<td>2.87</td>
<td>1285</td>
<td>1</td>
</tr>
<tr>
<th>4</th>
<td>14.38</td>
<td>1.87</td>
<td>2.38</td>
<td>12.0</td>
<td>102</td>
<td>3.30</td>
<td>3.64</td>
<td>0.29</td>
<td>2.96</td>
<td>7.50</td>
<td>1.20</td>
<td>3.00</td>
<td>1547</td>
<td>1</td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p>b. Store the cluster numbers under label column in the df2 dataframe (display first 5 rows of df2 dataframe to make sure cluster_label column is added)</p>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [28]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span><span class="n">df2</span><span class="p">[</span><span class="s1">'cluster_label'</span><span class="p">]</span><span class="o">=</span><span class="n">kmeans</span><span class="o">.</span><span class="n">labels_</span>
<span class="n">df2</span><span class="o">.</span><span class="n">head</span><span class="p">(</span><span class="mi">5</span><span class="p">)</span>
</pre></div>
</div>
</div>
</div>
</div>
<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>
<div class="jp-OutputArea jp-Cell-outputArea">
<div class="jp-OutputArea-child">
<div class="jp-OutputPrompt jp-OutputArea-prompt"></div>
<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="application/vnd.jupyter.stderr" tabindex="0">
<pre>
<span class="ansi-red-fg">---------------------------------------------------------------------------</span>
<span class="ansi-red-fg">TypeError</span>                                 Traceback (most recent call last)
<span class="ansi-cyan-fg">Cell</span><span class="ansi-cyan-fg"> </span><span class="ansi-green-fg">In[28]</span><span class="ansi-green-fg">, line 1</span>
<span class="ansi-green-fg">----&gt; </span><span class="ansi-green-fg">1</span> df2[<span class="ansi-yellow-fg">'cluster_label'</span>]=kmeans.labels_
<span class="ansi-green-fg">      2</span> df2.head(<span class="ansi-green-fg">5</span>)

<span class="ansi-red-fg">TypeError</span>: 'KMeans' object does not support item assignment</pre>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 8: Plot the KMeans clustering results using a scatterplot.</strong></p>
<ul>
<li>Change the color of the dots based on cluster 'label'.</li>
<li>Add the x-axis label: 'Phenols'.</li>
<li>Add the y-axis label: 'Flavanoids'.</li>
</ul>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In [ ]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
<div class="cm-editor cm-s-jupyter">
<div class="highlight hl-ipython3"><pre><span></span> 
</pre></div>
</div>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
<p><strong>Question 9: Interpret the results in detail. What does each cluster tell us?</strong></p>
</div>
</div>
</div>
</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper" tabindex="0">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" data-mime-type="text/markdown">
</div>
</div>
</div>
</div>
</main>
</body>
</html>
