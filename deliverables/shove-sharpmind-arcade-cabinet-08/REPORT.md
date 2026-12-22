<｜｜DSML｜｜ calls>
<｜｜DSML｜｜ invoke name="bash">
<｜｜DSML｜｜ parameter name="command" string="true">ls -la; echo ---; ls -la Artifacts/fd636d678c5d/ 2>/dev/null; echo ---; ls -la Repository 2>/dev/null; echo ---; ls -la Repository/deliverables 2>/dev/null</｜｜DSML｜｜ parameter>
</｜｜DSML｜｜ invoke>
<｜｜DSML｜｜ invoke name="bash">
<｜｜DSML｜｜ parameter name="command" string="true">cat decisions.md 2>/dev/null | head -30; echo "--- README tail ---"; tail -20 Repository/README.md 2>/dev/null; echo "--- games count ---"; grep -c 'class="cabinet"' Repository/index.html 2>/dev/null; grep -o '[0-9][0-9] games\|[0-9][0-9] machines' Repository/index.html 2>/dev/null | head</｜｜DSML｜｜ parameter>
</｜｜DSML｜｜ invoke>
</｜｜DSML｜｜ calls>