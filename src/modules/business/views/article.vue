<template>
	<cl-crud ref="Crud">
		<cl-row>
			<!-- 刷新按钮 -->
			<cl-refresh-btn />
			<!-- 新增按钮 -->
			<cl-add-btn />
			<!-- 删除按钮 -->
			<cl-multi-delete-btn />
			<cl-flex1 />
			<!-- 条件搜索 -->
			<cl-search ref="Search" />
		</cl-row>

		<cl-row>
			<!-- 数据表格 -->
			<cl-table ref="Table" />
		</cl-row>

		<cl-row>
			<cl-flex1 />
			<!-- 分页控件 -->
			<cl-pagination />
		</cl-row>

		<!-- 新增、编辑 -->
		<cl-upsert ref="Upsert" />
	</cl-crud>
</template>

<script lang="ts" setup>
defineOptions({
	name: "business-article",
});

import { useCrud, useTable, useUpsert, useSearch } from "@cool-vue/crud";
import { useCool } from "/@/cool";
import { useI18n } from "vue-i18n";
import { reactive } from "vue";

const { service } = useCool();
const { t } = useI18n();

// 选项
const options = reactive({
	status: [
		{ label: t("草稿"), value: 0 },
		{ label: t("已发布"), value: 1 },
		{ label: t("已下架"), value: 2 },
	],
});

// cl-upsert
const Upsert = useUpsert({
	items: [
		{
			label: t("标题"),
			prop: "title",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
			required: true,
		},
		{
			label: t("内容"),
			prop: "content",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
			required: true,
		},
		{
			label: t("选择作者"),
			prop: "authorId",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("选择分类"),
			prop: "categoryId",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("标签"),
			prop: "tags",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("摘要"),
			prop: "summary",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("描述"),
			prop: "description",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("状态"),
			prop: "status",
			component: { name: "el-radio-group", options: options.status },
			value: 0,
			required: true,
		},
		{
			label: t("封面图"),
			prop: "coverImage",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("发布时间"),
			prop: "publishTime",
			component: {
				name: "el-date-picker",
				props: { type: "datetime", valueFormat: "YYYY-MM-DD HH:mm:ss" },
			},
			span: 12,
		},
		{
			label: t("阅读量"),
			prop: "viewCount",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
			required: true,
		},
		{
			label: t("点赞数"),
			prop: "likeCount",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
			required: true,
		},
		{
			label: t("评论数"),
			prop: "commentCount",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
			required: true,
		},
		{
			label: t("SEO关键词"),
			prop: "seoKeywords",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("SEO描述"),
			prop: "seoDescription",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("是否置顶"),
			prop: "isTop",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
			required: true,
		},
		{
			label: t("是否推荐"),
			prop: "isRecommend",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
			required: true,
		},
		{
			label: t("排序"),
			prop: "sort",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
			required: true,
		},
		{
			label: t("来源"),
			prop: "source",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("来源链接"),
			prop: "sourceUrl",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("是否允许评论"),
			prop: "allowComment",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
			required: true,
		},
		{
			label: t("密码"),
			prop: "password",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
		{
			label: t("备注"),
			prop: "remark",
			component: { name: "el-input", props: { clearable: true } },
			span: 12,
		},
	],
});

// cl-table
const Table = useTable({
	columns: [
		{ type: "selection" },
		{ label: t("类别名称"), prop: "categoryName", minWidth: 120 },
		{ label: t("昵称"), prop: "authorNickName", minWidth: 120 },
		{ label: t("姓名"), prop: "authorName", minWidth: 120 },
		{ label: t("标题"), prop: "title", minWidth: 120 },
		{ label: t("内容"), prop: "content", minWidth: 120 },
		{ label: t("作者ID"), prop: "authorId", minWidth: 120 },
		{ label: t("分类ID"), prop: "categoryId", minWidth: 120 },
		{ label: t("标签"), prop: "tags", minWidth: 120 },
		{ label: t("摘要"), prop: "summary", minWidth: 120 },
		{ label: t("描述"), prop: "description", minWidth: 120 },
		{
			label: t("状态"),
			prop: "status",
			minWidth: 120,
			dict: options.status,
		},
		{ label: t("封面图"), prop: "coverImage", minWidth: 120 },
		{
			label: t("发布时间"),
			prop: "publishTime",
			minWidth: 170,
			sortable: "custom",
			component: { name: "cl-date-text" },
		},
		{ label: t("阅读量"), prop: "viewCount", minWidth: 120 },
		{ label: t("点赞数"), prop: "likeCount", minWidth: 120 },
		{ label: t("评论数"), prop: "commentCount", minWidth: 120 },
		{ label: t("SEO关键词"), prop: "seoKeywords", minWidth: 120 },
		{ label: t("SEO描述"), prop: "seoDescription", minWidth: 120 },
		{ label: t("是否置顶"), prop: "isTop", minWidth: 120 },
		{ label: t("是否推荐"), prop: "isRecommend", minWidth: 120 },
		{ label: t("排序"), prop: "sort", minWidth: 120 },
		{ label: t("来源"), prop: "source", minWidth: 120 },
		{ label: t("来源链接"), prop: "sourceUrl", minWidth: 120 },
		{ label: t("是否允许评论"), prop: "allowComment", minWidth: 120 },
		{ label: t("密码"), prop: "password", minWidth: 120 },
		{ label: t("备注"), prop: "remark", minWidth: 120 },
		{
			label: t("创建时间"),
			prop: "createTime",
			minWidth: 170,
			sortable: "desc",
			component: { name: "cl-date-text" },
		},
		{
			label: t("更新时间"),
			prop: "updateTime",
			minWidth: 170,
			sortable: "custom",
			component: { name: "cl-date-text" },
		},
		{ type: "op", buttons: ["edit", "delete"] },
	],
});

// cl-search
const Search = useSearch();

// cl-crud
const Crud = useCrud(
	{
		service: service.business.article,
	},
	(app) => {
		app.refresh();
	},
);

// 刷新
function refresh(params?: any) {
	Crud.value?.refresh(params);
}
</script>
