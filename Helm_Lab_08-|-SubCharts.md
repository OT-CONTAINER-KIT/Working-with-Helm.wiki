## Helm_Lab_08

## Purpose

The Purpose of this lab is to give the understanding SubCharts ```(sometimes called a partial or a subtemplate).```

**To get going, let's take a quick look at SubChartsTemplate**

To this point we have been working only with one chart. But charts can have dependencies, called **subcharts**, that also have their own values and templates

In this section we will see Sharing Templates with Subcharts.

Parent charts and subcharts can share templates. Any defined block in any chart is available to other charts.

For example, we can define a simple template like this:
```bash
{{- define "labels" }}from: mychart{{ end }}
```
Thus, the labels chart can be included from any other chart.

While chart developers have a choice between include and template, one advantage of using include is that include can dynamically reference templates:

```bash
{{ include $mytemplate }}
```


