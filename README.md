import { Suspense } from "react";
import { searchMods } from "@/lib/modrinth";
import ModCard from "@/components/ModCard";
import SearchBar from "@/components/SearchBar";
import FilterBar from "@/components/FilterBar";
import Pagination from "@/components/Pagination";

const LIMIT = 20;

interface PageProps {
  searchParams: Promise<{ q?: string; page?: string; loader?: string; category?: string }>;
}

export default async function Home({ searchParams }: PageProps) {
  const params = await searchParams;
  const query = params.q ?? "";
  const page = Math.max(1, parseInt(params.page ?? "1", 10));
  const loader = params.loader ?? "";
  const category = params.category ?? "";
  const offset = (page - 1) * LIMIT;

  let result;
  try {
    result = await searchMods(query, offset, LIMIT, category ? [category] : [], loader ? [loader] : []);
  } catch {
    result = { hits: [], total_hits: 0, offset: 0, limit: LIMIT };
  }

  const totalPages = Math.ceil(result.total_hits / LIMIT);

  return (
    <div className="min-h-screen bg-neutral-900 text-white">
      <header className="border-b border-neutral-800 bg-neutral-900/80 backdrop-blur-sm sticky top-0 z-10">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex items-center gap-4">
          <div className="flex items-center gap-2 flex-shrink-0">
            <span className="text-2xl">⚒️</span>
            <span className="font-bold text-lg text-orange-400">Blackforge</span>
          </div>
          <Suspense fallback={<div className="flex-1 h-10 bg-neutral-800 rounded-xl animate-pulse" />}>
            <SearchBar defaultValue={query} />
          </Suspense>
        </div>
      </header>
      <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        {!query && page === 1 && !loader && !category && (
          <div className="text-center mb-10">
            <h1 className="text-4xl sm:text-5xl font-bold mb-3">
              Forge Your <span className="text-orange-400">Minecraft Experience</span>
            </h1>
            <p className="text-neutral-400 text-lg max-w-xl mx-auto">
              Browse thousands of mods from Modrinth. Search, filter by loader or category, and download with one click.
            </p>
          </div>
        )}
        <div className="mb-6">
          <Suspense fallback={null}><FilterBar /></Suspense>
        </div>
        {/* mod grid, pagination, footer... */}
      </main>
    </div>
  );
}
