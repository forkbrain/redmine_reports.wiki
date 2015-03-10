Welcome to the redmine_reports wiki!

### How to fix Internal Error in Redmine 3.0.0

Redmine have bug in function `Issue.by_subreport`. We need to replace new code to old, from 2.6.2 version.

Find function in _app/models/issue.rb (line 1251)_

    def self.by_subproject(project)
      r = count_and_group_by(:project => project, :with_subprojects => true, :association => :project)
      r.reject {|r| r["project_id"] == project.id.to_s}
    end

And replace it

    def self.by_subproject(project)
      # r = count_and_group_by(:project => project, :with_subprojects => true, :association => :project)
      # r.reject {|r| r["project_id"] == project.id.to_s}
      ActiveRecord::Base.connection.select_all("select    s.id as status_id,
                                                  s.is_closed as closed,
                                                  #{Issue.table_name}.project_id as project_id,
                                                  count(#{Issue.table_name}.id) as total
                                                from
                                                  #{Issue.table_name}, #{Project.table_name}, #{IssueStatus.table_name} s
                                                where
                                                  #{Issue.table_name}.status_id=s.id
                                                  and #{Issue.table_name}.project_id = #{Project.table_name}.id
                                                  and #{visible_condition(User.current, :project => project, :with_subprojects => true)}
                                                  and #{Issue.table_name}.project_id <> #{project.id}
                                                group by s.id, s.is_closed, #{Issue.table_name}.project_id") if project.descendants.active.any?
    end